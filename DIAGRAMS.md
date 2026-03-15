# Diagram 1 : AI Security Architecture

User
   ↓
API Gateway
   ↓
AI Security Layer
(prompt filtering / validation)
   ↓
LLM Service
   ↓
Vector Database
   ↓
Enterprise Data

### Security layers:
IAM
data masking
monitoring
anomaly detection

# Diagram 2 : AI Threat Model
Threats
prompt injection
adversarial inputs
data poisoning
model theft
supply chain attacks
Mitigation
input validation
model monitoring
dataset validation
RBAC

# Diagram 3 : Secure ML Pipeline


Training Data
   ↓
Data Validation
   ↓
Model Training
   ↓
Security Scanning
   ↓
Model Registry
   ↓
Deployment Pipeline
### Security checks:
dataset integrity
model artifact signing
vulnerability scanning
# Diagram 4 : AI Governance Framework
Layers
Policy
Risk Management
Security Controls
Monitoring
Compliance
### Frameworks:
NIST AI RMF
ISO 42001
SOC2 AI controls
Diagram 5
LLM Security Defense Model
Attack types
prompt injection
data exfiltration
jailbreak prompts
Defenses
prompt guardrails
output filtering
RAG isolation
API access control