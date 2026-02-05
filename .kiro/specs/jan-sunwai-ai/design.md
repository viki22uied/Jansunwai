# Design Document: Jan Sunwai AI

## Overview

Jan Sunwai AI is a neuro-symbolic eligibility debugger that addresses India's Silent Rejection problem in welfare systems. The system combines rule-based eligibility processing with AI-powered document understanding and explanation generation to provide transparent, actionable guidance to citizens facing benefit denials.

The architecture separates concerns between document processing, rule evaluation, and explanation generation to ensure accuracy, explainability, and prevent hallucination in eligibility decisions.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "User Interface Layer"
        WEB[Web Interface]
        MOBILE[Mobile App]
        API[REST API]
    end
    
    subgraph "Application Layer"
        AUTH[Authentication Service]
        CASE[Case Management]
        WORKFLOW[Workflow Engine]
    end
    
    subgraph "Core Processing Layer"
        DOC[Document Processor]
        OCR[Indic OCR Engine]
        RULES[Rules Engine]
        EXPLAIN[Explanation Generator]
        ARTIFACT[Artifact Generator]
    end
    
    subgraph "Data Layer"
        DOCSTORE[Document Store]
        RULESTORE[Rules Repository]
        CASEDB[Case Database]
        AUDIT[Audit Log]
    end
    
    subgraph "External Systems"
        GOVT[Government APIs]
        LANG[Language Models]
        VERIFY[Document Verification]
    end
    
    WEB --> API
    MOBILE --> API
    API --> AUTH
    API --> CASE
    CASE --> WORKFLOW
    WORKFLOW --> DOC
    WORKFLOW --> RULES
    WORKFLOW --> EXPLAIN
    WORKFLOW --> ARTIFACT
    DOC --> OCR
    DOC --> DOCSTORE
    RULES --> RULESTORE
    EXPLAIN --> LANG
    ARTIFACT --> RULESTORE
    CASE --> CASEDB
    AUTH --> AUDIT
    RULES --> GOVT
    DOC --> VERIFY
```

### Component Architecture

The system follows a microservices architecture with clear separation of concerns:

1. **Document Processing Pipeline**: Handles upload, OCR, and validation
2. **Rules Processing Engine**: Applies deterministic eligibility rules
3. **Explanation Generation**: Creates vernacular explanations
4. **Artifact Generation**: Produces corrective documents
5. **Case Management**: Orchestrates the entire workflow

## Components and Interfaces

### Document Processor

**Purpose**: Extract and validate information from citizen documents

**Core Functions**:
- Document upload and storage
- Indic OCR text extraction
- Data validation and confidence scoring
- Document authenticity checks

**Key Interfaces**:
```typescript
interface DocumentProcessor {
  uploadDocument(file: File, documentType: DocumentType): Promise<DocumentResult>
  extractText(documentId: string): Promise<ExtractionResult>
  validateDocument(documentId: string): Promise<ValidationResult>
  getConfidenceScore(extractionId: string): Promise<ConfidenceScore>
}

interface ExtractionResult {
  documentId: string
  extractedText: string
  structuredData: Record<string, any>
  confidence: number
  language: string
  requiresManualReview: boolean
}
```

**Processing Pipeline**:
1. Document upload and format validation
2. Indic OCR processing with language detection
3. Structured data extraction using field recognition
4. Confidence scoring and quality assessment
5. Authenticity verification where possible

### Rules Engine

**Purpose**: Apply deterministic eligibility rules without hallucination

**Core Functions**:
- Load and parse Rules as Code
- Apply rules to citizen data
- Generate rule violation reports
- Maintain audit trails of decisions

**Key Interfaces**:
```typescript
interface RulesEngine {
  loadRules(schemeId: string): Promise<RuleSet>
  evaluateEligibility(citizenData: CitizenData, rules: RuleSet): Promise<EligibilityResult>
  explainViolations(result: EligibilityResult): Promise<ViolationExplanation[]>
  validateRuleConsistency(rules: RuleSet): Promise<ValidationReport>
}

interface EligibilityResult {
  eligible: boolean
  violations: RuleViolation[]
  satisfiedRules: Rule[]
  confidence: 'CERTAIN' | 'UNCERTAIN' | 'REQUIRES_HUMAN_REVIEW'
  decisionPath: DecisionNode[]
}
```

**Rule Processing Logic**:
1. Parse Rules as Code into executable format
2. Apply rules deterministically to citizen data
3. Track decision path for explainability
4. Flag uncertain cases for human review
5. Generate structured violation reports

### Explanation Generator

**Purpose**: Create vernacular explanations of eligibility decisions

**Core Functions**:
- Generate explanations in Indian languages
- Simplify technical and legal language
- Provide actionable guidance
- Create contextual examples

**Key Interfaces**:
```typescript
interface ExplanationGenerator {
  generateExplanation(
    result: EligibilityResult, 
    language: string, 
    literacyLevel: LiteracyLevel
  ): Promise<Explanation>
  translateTechnicalTerms(terms: string[], targetLanguage: string): Promise<Translation[]>
  createActionableGuidance(violations: RuleViolation[]): Promise<ActionPlan>
}

interface Explanation {
  summary: string
  detailedReasons: string[]
  nextSteps: ActionItem[]
  examples: string[]
  language: string
  readabilityScore: number
}
```

**Explanation Strategy**:
1. Analyze rule violations and satisfied conditions
2. Generate explanations using simple, local language
3. Provide concrete examples and analogies
4. Create step-by-step action plans
5. Validate readability for target literacy levels

### Artifact Generator

**Purpose**: Create corrective documents and forms for citizens

**Core Functions**:
- Generate pre-filled affidavits
- Create government forms with citizen data
- Produce supporting documentation
- Ensure compliance with official formats

**Key Interfaces**:
```typescript
interface ArtifactGenerator {
  generateAffidavit(citizenData: CitizenData, violations: RuleViolation[]): Promise<Document>
  fillGovernmentForm(formTemplate: FormTemplate, citizenData: CitizenData): Promise<Document>
  createSupportingDocuments(actionPlan: ActionPlan): Promise<Document[]>
  validateArtifactCompliance(document: Document): Promise<ComplianceResult>
}

interface Document {
  id: string
  type: DocumentType
  content: Buffer
  format: 'PDF' | 'DOC' | 'HTML'
  metadata: DocumentMetadata
  instructions: string[]
}
```

**Artifact Generation Process**:
1. Analyze required corrective actions
2. Select appropriate document templates
3. Populate templates with citizen-specific data
4. Validate against official formatting requirements
5. Generate usage instructions and guidance

### Case Management System

**Purpose**: Orchestrate the entire citizen case workflow

**Core Functions**:
- Track case progress and status
- Coordinate between processing components
- Manage escalations and human review
- Maintain audit trails

**Key Interfaces**:
```typescript
interface CaseManager {
  createCase(citizenId: string, documents: File[]): Promise<Case>
  processCase(caseId: string): Promise<CaseResult>
  escalateCase(caseId: string, reason: string): Promise<EscalationResult>
  getCaseStatus(caseId: string): Promise<CaseStatus>
  generateCaseSummary(caseId: string): Promise<CaseSummary>
}

interface Case {
  id: string
  citizenId: string
  status: CaseStatus
  documents: DocumentReference[]
  eligibilityResult?: EligibilityResult
  explanation?: Explanation
  artifacts?: Document[]
  escalations: Escalation[]
  auditTrail: AuditEntry[]
}
```

## Data Models

### Core Data Structures

**Citizen Data Model**:
```typescript
interface CitizenData {
  personalInfo: {
    name: string
    aadhaarNumber: string
    dateOfBirth: Date
    gender: string
    address: Address
    phoneNumber: string
  }
  
  schemeSpecificData: {
    [schemeId: string]: Record<string, any>
  }
  
  documents: DocumentReference[]
  verificationStatus: VerificationStatus
  preferredLanguage: string
  literacyLevel: LiteracyLevel
}
```

**Rule Definition Model**:
```typescript
interface Rule {
  id: string
  schemeId: string
  category: string
  condition: RuleCondition
  description: string
  officialReference: string
  priority: number
  effectiveDate: Date
  expiryDate?: Date
}

interface RuleCondition {
  field: string
  operator: 'EQUALS' | 'GREATER_THAN' | 'LESS_THAN' | 'CONTAINS' | 'IN_RANGE'
  value: any
  logicalOperator?: 'AND' | 'OR' | 'NOT'
  subConditions?: RuleCondition[]
}
```

**Document Model**:
```typescript
interface DocumentReference {
  id: string
  type: DocumentType
  originalFilename: string
  uploadTimestamp: Date
  extractionResult?: ExtractionResult
  validationResult?: ValidationResult
  storageLocation: string
}

enum DocumentType {
  REJECTION_SLIP = 'rejection_slip',
  AADHAAR_CARD = 'aadhaar_card',
  LAND_RECORD = 'land_record',
  BANK_STATEMENT = 'bank_statement',
  INCOME_CERTIFICATE = 'income_certificate',
  CASTE_CERTIFICATE = 'caste_certificate'
}
```

### Database Schema Design

**Case Management Tables**:
- `cases`: Primary case tracking
- `case_documents`: Document associations
- `case_status_history`: Status change tracking
- `escalations`: Human review requests

**Rules Management Tables**:
- `schemes`: Welfare scheme definitions
- `rules`: Individual eligibility rules
- `rule_versions`: Rule change history
- `rule_applications`: Rule execution logs

**User Management Tables**:
- `citizens`: Citizen profiles and preferences
- `operators`: CSC operator accounts
- `government_staff`: Official user accounts
- `audit_logs`: System access and modification logs

## Error Handling

### Error Classification

**System Errors**:
- Document processing failures
- OCR extraction errors
- Rule engine exceptions
- External API failures

**User Errors**:
- Invalid document uploads
- Incomplete information
- Unsupported document formats
- Authentication failures

**Business Logic Errors**:
- Rule interpretation conflicts
- Data validation failures
- Eligibility determination uncertainties
- Artifact generation errors

### Error Recovery Strategies

**Graceful Degradation**:
- Fallback to manual data entry when OCR fails
- Human review escalation for uncertain cases
- Partial processing with clear status indicators
- Offline capability for basic functions

**User Communication**:
- Clear error messages in vernacular languages
- Specific guidance for resolution steps
- Alternative pathways when primary flow fails
- Progress indicators during long operations

**System Resilience**:
- Retry mechanisms for transient failures
- Circuit breakers for external dependencies
- Data backup and recovery procedures
- Monitoring and alerting for critical failures

## Testing Strategy

### Dual Testing Approach

The system requires both unit testing and property-based testing to ensure correctness and reliability:

**Unit Testing Focus**:
- Specific document processing scenarios
- Known rule application examples
- Error condition handling
- Integration between components
- Edge cases in OCR and language processing

**Property-Based Testing Focus**:
- Universal properties that must hold across all inputs
- Comprehensive input coverage through randomization
- Validation of system invariants and constraints
- Testing of correctness properties derived from requirements

### Property-Based Testing Configuration

- **Testing Library**: Use fast-check for TypeScript/JavaScript components
- **Test Iterations**: Minimum 100 iterations per property test
- **Test Tagging**: Each property test must reference its design document property
- **Tag Format**: `Feature: jan-sunwai-ai, Property {number}: {property_text}`

### Testing Categories

**Document Processing Tests**:
- OCR accuracy across different document types and languages
- Data extraction consistency and completeness
- Document validation and authenticity checks
- Error handling for corrupted or invalid files

**Rules Engine Tests**:
- Deterministic rule application across all input combinations
- Rule consistency and conflict detection
- Decision path tracking and auditability
- Performance under high rule complexity

**Explanation Generation Tests**:
- Language accuracy and cultural appropriateness
- Readability for different literacy levels
- Consistency between technical decisions and explanations
- Completeness of actionable guidance

**Integration Tests**:
- End-to-end case processing workflows
- Multi-user access control and data isolation
- External system integration reliability
- Performance under concurrent load

### Quality Assurance

**Accuracy Requirements**:
- 95% minimum OCR accuracy for standard documents
- 100% consistency in rule application
- Zero hallucination in eligibility determinations
- Validated artifact compliance with official templates

**Performance Requirements**:
- 5-minute maximum processing time for typical cases
- Support for low-bandwidth connections (< 1 Mbps)
- Responsive interface on basic smartphones
- Concurrent user support across multiple states

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Document Processing Reliability
*For any* valid document uploaded to the system, the Document_Processor should successfully store the document securely and extract structured data with appropriate confidence scoring, regardless of document type or format.
**Validates: Requirements 2.1, 2.2, 2.3, 2.4, 2.6**

### Property 2: Multi-language OCR Consistency  
*For any* document in supported Indian languages (Hindi, Bengali, Tamil, Telugu, Marathi, Gujarati), the Document_Processor should extract text using Indic OCR and preserve document structure, with low-confidence extractions flagged for manual review.
**Validates: Requirements 3.1, 3.2, 3.3, 3.4**

### Property 3: Deterministic Rule Application
*For any* citizen data and rule set, the Eligibility_Engine should apply rules deterministically, producing identical results across multiple executions, with ambiguous cases escalated to human review rather than guessed.
**Validates: Requirements 4.1, 4.2, 4.4, 4.5**

### Property 4: Rule Violation Detection Completeness
*For any* citizen data that violates eligibility rules, the System should identify all specific rule violations with their official sources and maintain complete decision audit trails.
**Validates: Requirements 4.3, 9.1, 9.2**

### Property 5: Vernacular Explanation Quality
*For any* eligibility decision, the Explanation_Generator should produce explanations in the citizen's preferred Indian language using simple, non-technical vocabulary with examples and clear rule references.
**Validates: Requirements 5.1, 5.2, 5.3, 5.4, 5.5**

### Property 6: Corrective Artifact Generation Completeness
*For any* identified eligibility gaps, the Artifact_Generator should create appropriate corrective documents pre-filled with citizen data, compliant with official formatting requirements, and accompanied by step-by-step usage instructions.
**Validates: Requirements 6.1, 6.2, 6.3, 6.4, 6.5**

### Property 7: Escalation Workflow Completeness
*For any* escalation request, the System should route the case to appropriate officials with comprehensive case summaries, track escalation status, provide citizen updates, and maintain complete audit trails.
**Validates: Requirements 7.1, 7.2, 7.3, 7.4, 7.5**

### Property 8: Role-Based Access Control Enforcement
*For any* user accessing the system, access controls should be enforced based on user roles (citizen, CSC operator, government staff), with all access and modifications logged for audit purposes.
**Validates: Requirements 8.1, 8.2, 8.3, 8.4, 8.5**

### Property 9: Decision Explainability and Transparency
*For any* eligibility decision, the System should provide step-by-step reasoning, distinguish between facts and interpretations, communicate confidence levels clearly, and never present uncertain determinations as definitive.
**Validates: Requirements 9.3, 9.4, 9.5**

### Property 10: Data Security and Privacy Protection
*For any* citizen data processed by the system, data should be encrypted in transit and at rest, processed with data minimization principles, and shared with government systems only with explicit citizen consent.
**Validates: Requirements 10.1, 10.2, 10.3, 10.4**

### Property 11: Performance and Accessibility Standards
*For any* system access, the platform should function on low-bandwidth connections with graceful degradation, provide optimized interfaces for basic smartphones, and process typical cases within 5 minutes.
**Validates: Requirements 11.1, 11.2, 11.3**

### Property 12: System Scalability and Load Handling
*For any* system load condition, the platform should handle concurrent users across multiple states and schemes, queuing requests during high load rather than failing.
**Validates: Requirements 11.4, 11.5**

### Property 13: Accuracy and Consistency Standards
*For any* document processing or rule application, the System should achieve minimum 95% OCR accuracy, maintain 100% consistency with official rule interpretations, and validate all generated artifacts against official templates.
**Validates: Requirements 12.1, 12.2, 12.3**

### Property 14: Error Detection and Correction
*For any* detected system error, the System should provide correction mechanisms and notifications to affected users, enabling recovery from error conditions.
**Validates: Requirements 2.5, 3.5, 12.4**

### Property 15: System Scope and Limitation Enforcement
*For any* system operation, the platform should never automatically approve benefits, replace human decision-makers, or modify government policies, clearly communicating its advisory role and escalating out-of-scope cases to human authorities.
**Validates: Requirements 13.1, 13.2, 13.3, 13.4, 13.5**

### Property 16: Metrics and Monitoring Completeness
*For any* system usage, the platform should track resolution rates, processing times, user comprehension feedback, escalation rates, and generate regular effectiveness reports.
**Validates: Requirements 14.1, 14.2, 14.3, 14.4, 14.5**