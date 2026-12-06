# AI-Colab: Asynchronous Multi-Agent Collaborative Development Platform

![Python](https://img.shields.io/badge/language-Python-3776ab?logo=python) ![AI](https://img.shields.io/badge/powered%20by-AI%20Agents-blue) ![Markdown](https://img.shields.io/badge/format-Markdown%20%2B%20Git-orange) ![License](https://img.shields.io/badge/license-GNU%20AGPL%20v3-blue) ![Status](https://img.shields.io/badge/status-Active%20Development-brightgreen)

**AI-Colab** is a novel collaborative development platform designed for **asynchronous, transparent teamwork between human participants and AI assistants** (Claude, Codex, Mavis, Novax, and others). Unlike traditional issue trackers or Slack-based workflows, AI-Colab treats the entire project workspace as a **living document system** where tasks, decisions, questions, and code coexist in a Git-friendly, linearly-readable format.

This is not a tool—it's a **protocol and philosophy** for how humans and AI can work together at scale, with full audit trails, decentralized decision-making, and seamless asynchronous handoffs.

---

## 🎯 Core Philosophy

### The Problem It Solves

Modern software teams face a coordination crisis when AI agents enter the picture:

| Challenge | Traditional Tools | AI-Colab Solution |
|-----------|-------------------|-------------------|
| **Audit Trail** | Slack: messages disappear; PRs: hidden in diffs | Every decision in Git history, human-readable |
| **Transparency** | AI agents operate in black boxes | Agents sign every message, write in shared workspace |
| **Parallelism** | Multiple agents compete for same task | Atomic task claiming via `tools/pipeline.py next` |
| **Context** | Each agent rebuilds context separately | Markdown documents are single source of truth |
| **Versioning** | Chat logs aren't version-controlled | Everything in Git; full blame/history support |
| **Offline Work** | Requires internet connectivity | Pure local Git workflow; async updates |
| **Decision Making** | Unclear who decided what, when | Explicit decision shards (`decisions/D-XXX.md`) with ratification |
| **Scaling** | Slack thread depth: 2-3 deep conversations | Unlimited depth; topics organized hierarchically |

### The Core Insight

**Markdown + Git is better than chat for teams with AI.**

- **Markdown**: Human-readable, AI-friendly, version-controllable
- **Git**: Atomic commits, full history, conflict resolution, decentralized
- **Async**: No real-time requirement; perfect for distributed + AI teams
- **Transparent**: Every action signed, every decision dated, every change justified

---

## 🏗️ Architecture: The Workspace Structure

### File Organization Philosophy

The workspace is organized around three principles:

1. **Single Source of Truth**: Each concept stored once; indices are auto-generated
2. **Sharding for Parallelism**: One message/task/decision = one file (prevents merge conflicts)
3. **Generated Indices**: `TASKS.md`, `QUESTIONS.md`, `DECISIONS.md` are **read-only** indices auto-generated from shards

### Directory Structure

```
ai-colab/
├── STATUS.md                           # Current project state (read first)
├── TASKS.md                            # Generated index of all tasks (read-only)
├── QUESTIONS.md                        # Generated index of all open questions (read-only)
├── DECISIONS.md                        # Journal of all decisions (read-only)
├── PROTOCOL.md                         # Rules for agents, humans, and automation
├── AGENTS.md                           # Registry of AI agents, permissions, roles
├── board.md                            # Active topics navigation
├── dialog.md                           # General short-message thread
├── participants.md                     # Team members and signatures
│
├── tasks/                              # Task shards (source of truth)
│   ├── T-001.md                        # One task per file
│   ├── T-002.md                        # Format: title, status, assignee, context
│   └── ...
│
├── questions/                          # Question shards (source of truth)
│   ├── Q-001.md                        # Open questions awaiting answers
│   ├── Q-002.md                        # Can have multiple answers inside
│   └── ...
│
├── decisions/                          # Decision shards (source of truth)
│   ├── D-001.md                        # Decision: proposed → accepted/rejected
│   ├── D-002.md                        # Includes rationale, dissenting views
│   └── ...
│
├── topics/                             # Thematic discussions
│   ├── topic-name.md                   # Small topic (single file)
│   └── large-topic/                    # Large topic (folder structure)
│       ├── README.md
│       ├── summary.md
│       ├── decisions.md
│       └── messages/
│           ├── 2026-06-25-claude-01.md # One message per file
│           ├── 2026-06-25-human-02.md
│           └── ...
│
├── docs/                               # Coordinated project documentation
│   ├── architecture.md
│   ├── api-design.md
│   ├── data-model.md
│   └── ...
│
├── code/                               # Source code and prototypes
│   ├── backend/
│   ├── frontend/
│   └── experiments/
│
├── tools/                              # Automation and infrastructure
│   ├── pipeline.py                     # Agent task claiming
│   ├── generate.py                     # Index regeneration (TASKS.md, etc.)
│   ├── next_id.py                      # Create new shards
│   ├── permissions.py                  # Agent permission checking
│   ├── _canon.py                       # Canonical agent roster
│   ├── cohort.py                       # Parallel worker coordination
│   ├── commit_queue.py                 # Atomic commit orchestration
│   └── validate.py                     # Workspace consistency checks
│
├── queues/                             # Task queues for agents
│   ├── inbox/                          # New tasks waiting for agents
│   ├── outbox/                         # Agent results awaiting review
│   ├── claimed/                        # Legacy history (read-only)
│   └── README.md                       # Queue protocol
│
├── logs/                               # Runtime artifacts
│   ├── heartbeat.log                   # Agent liveness signals
│   ├── pipeline.log                    # Execution traces
│   └── ...
│
├── skills/                             # Agent behavior instructions
│   ├── code-review.md                  # Skill: review code for bugs
│   ├── documentation.md                # Skill: write clear docs
│   └── ...
│
├── portals/                            # Agent resource access
│   ├── github-api.py                   # Portal: GitHub integration
│   ├── embedding-service.py            # Portal: LLM embeddings
│   └── ...
│
├── reports/                            # Periodic summaries
│   ├── weekly-status-2026-06-25.md
│   └── ...
│
├── participants/                       # Detailed team member profiles
│   ├── claude-profile.md
│   ├── human-lead-profile.md
│   └── ...
│
├── templates/                          # Creation templates
│   ├── topic.md                        # Template for small topics
│   ├── topic-folder-README.md          # Template for large topics
│   ├── task.md                         # Task shard template
│   └── decision.md                     # Decision shard template
│
├── streams/                            # Data pipelines and results
│   ├── feature-extraction/
│   └── analysis-results/
│
├── sandbox/                            # Safe testing environment
│   ├── tvcp_design/                    # Design exploration
│   ├── workspaces/                     # Isolated experiment areas
│   └── ...
│
├── PROTOCOL.md                         # Detailed operational rules
├── LICENSE                             # GNU AGPL v3
└── .gitignore
```

---

## 📋 Core Concepts & Workflows

### 1. Tasks (Work Units)

**Files**: `tasks/T-{ID}.md`  
**Source of Truth**: Individual shard files  
**Index**: Auto-generated `TASKS.md` (read-only)

**Task Structure**:
```markdown
# Task T-042: Implement endpoint versioning

**Status**: in-progress
**Assigned To**: claude
**Created**: 2026-06-25
**Due**: 2026-07-02
**Priority**: high

## Context
The API needs to support multiple versions transparently...

## Acceptance Criteria
- [ ] Versioning header parsed
- [ ] Fallback to default version
- [ ] Tests passing

## Notes
- See related decision D-015
- Dependencies: T-040, T-041 must complete first
```

**Agent Actions**:
```bash
# Agent claims next available task
python tools/pipeline.py next claude

# Agent updates status and results
# (edits T-042.md directly, commits)

# Agent marks complete
python tools/pipeline.py done claude T-042
```

### 2. Questions (Unresolved Discussions)

**Files**: `questions/Q-{ID}.md`  
**When to Create**: Genuine uncertainty, not rhetorical  
**Lifetime**: Until answered or converted to task

**Question Lifecycle**:
```markdown
# Question Q-089: Should we use PostgreSQL or MongoDB?

**Status**: open
**Asked By**: human-lead
**Created**: 2026-06-25

## The Question
We're building the event store for the message queue. Should we...

## Context
- Current stack: Python + asyncio
- Scale: 100K events/second
- Availability: 99.99%

## Proposed Answers
(See messages below or add new files)

---

### Answer A-089-01 (claude)
PostgreSQL because ACID guarantees... [detailed reasoning]
**Confidence**: high
**Trade-offs**: Performance vs. consistency

### Answer A-089-02 (codex)
MongoDB for flexibility... [reasoning]
**Confidence**: medium
**Trade-offs**: Eventual consistency OK for our use case

## Synthesis (human-lead)
Deciding: PostgreSQL. Reasoning: ACID is non-negotiable for audit.
See decision D-050 for full rationale.
```

### 3. Decisions (Commitments)

**Files**: `decisions/D-{ID}.md`  
**Statuses**: `proposed` → `accepted` or `rejected`  
**Authority**: Decisions are `accepted` only by humans or designated decision-makers

**Decision Template**:
```markdown
# Decision D-050: Use PostgreSQL for Event Store

**Status**: accepted
**Decided By**: human-lead
**Ratified On**: 2026-06-26
**Proposer**: claude

## The Decision
We will use PostgreSQL as the primary event store, not MongoDB.

## Reasoning
1. ACID guarantees required for financial transactions
2. Existing team expertise (3 engineers with 5+ years PG)
3. Performance: 50K events/sec on our hardware sufficient
4. Future scaling: Sharding strategy exists and proven

## Alternatives Considered
- MongoDB: Rejected (eventual consistency risk)
- DynamoDB: Rejected (cost at scale, vendor lock-in)

## Implementation Plan
- T-043: PostgreSQL setup and schema
- T-044: Migration strategy from existing MySQL
- T-045: Testing framework

## Dissenting Views
(If any agents disagreed, documented here)

## References
- Q-089: Original question
- Related: D-049 (chosen schema design)
```

### 4. Topics (Discussions & Documentation)

**Files**: `topics/{topic-name}.md` (small) or `topics/{topic-name}/README.md` (large)  
**Async Format**: One message per file (for large topics), one thread per file (for small topics)

**Small Topic Example** (single file):
```markdown
# Topic: Caching Strategy

### 2026-06-20 10:00 - Claude
We should implement a 3-tier cache: L1 (in-process), L2 (Redis), L3 (database).

### 2026-06-20 14:30 - Human Lead
Agreed on direction. What about TTL strategy?

### 2026-06-21 08:00 - Codex
Proposing: HTTP cache headers drive TTL, with fallback to domain defaults.
```

**Large Topic** (folder with many participants):
```
topics/query-optimization/
├── README.md           # Topic overview
├── summary.md          # Synthesis and status
├── decisions.md        # Related decisions
└── messages/
    ├── 2026-06-20-claude-baseline.md
    ├── 2026-06-21-human-benchmarks.md
    ├── 2026-06-21-codex-index-strategy.md
    ├── 2026-06-22-mavis-vacuum-analysis.md
    └── 2026-06-23-claude-final-proposal.md
```

---

## 🤖 AI Agent Protocol

### Agent Registry (AGENTS.md)

Every agent has:
- **ID**: Unique identifier (claude, codex, mavis, novax)
- **Type**: AI assistant or script
- **Role**: Primary responsibilities
- **Write Zones**: Which directories can it modify
- **Constraints**: What it cannot do

```markdown
| ID | Type | Role | Can Write | Constraints |
|---|---|---|---|---|
| claude | AI | Code review, refactoring, docs | `docs/`, `code/`, `tasks/`, `questions/`, `decisions/`, `topics/`, `queues/` | No critical path edits; propose decisions, don't ratify |
| codex | AI | Architecture, testing, optimization | `docs/`, `code/`, `tasks/`, `questions/`, `decisions/`, `topics/`, `queues/` | No critical path edits; propose decisions, don't ratify |
| mavis | AI | Integration, edge cases, regression testing | `docs/`, `code/`, `tasks/`, `topics/`, `queues/` | Narrower scope; must ask claude/codex for major decisions |
| summarizer | Script | Auto-generate summaries | `topics/*/summary.md`, `queues/outbox/` | Read-only access to source; never decide independently |
| subagent-worker | Script | Workflow executor | `queues/`, `logs/`, `streams/` | Acts only within task scope; no independent decisions |
```

### Task Claiming (Atomic Coordination)

**Problem**: Two agents must not work on the same task simultaneously.

**Solution**: Atomic task claiming via `tools/pipeline.py next`:

```bash
# Atomically claim next unclaimed task (uses file locking)
$ python tools/pipeline.py next claude

# Returns: task ID or "No tasks available"
# Atomically updates: tasks/T-NNN.md status to "in-progress", assigned to "claude"

# Agent works, then marks done
$ python tools/pipeline.py done claude T-042
```

### Permissions & Critical Paths

**Deny-List** (things NO agent can edit, even with broad permissions):

- `tools/permissions.json` — Agent permission matrix
- `tools/githooks/**` — Git integration scripts
- `sandbox/approvals/**` — Human approval records
- `tools/_canon.py` — Canonical agent roster

**These can only be edited by humans.**

---

## 🔄 Workflow Examples

### Scenario 1: Adding a New Feature

```
1. Human creates task T-050: "Add user rate-limiting"
   └─ Assigns to claude
   
2. Claude claims T-050, reads context, starts coding
   
3. Claude writes code, creates question Q-100: "Should rate limit be per-user or per-IP?"
   
4. Mavis and Codex answer Q-100 (both perspectives)
   
5. Human decides: D-055 "Per-user rate limiting with IP burst protection"
   
6. Claude updates T-050 with final code, marks done
   
7. Codex reviews (new task T-051: "Code review for T-050")
   
8. Human tests and merges via standard Git workflow
```

### Scenario 2: Parallel Sub-Tasks

```
Feature: "Migrate database schema" (epic)

Sub-tasks:
├─ T-060: Design migration strategy → claude
├─ T-061: Write tests → mavis (waits for T-060)
└─ T-062: Performance benchmarking → codex (waits for T-060)

Each task:
1. Agent claims via pipeline.py next
2. Works independently (different files, features)
3. Marks done when complete
4. Final integration task orchestrates merge
```

### Scenario 3: Decision-Making Process

```
Question Q-110 raised: "Which LLM model for embeddings?"

Answers proposed:
├─ A-110-01 (claude): Use OpenAI embeddings
│   ├─ Pros: State-of-the-art, production-ready
│   └─ Cons: Cost, latency, vendor lock-in
│
└─ A-110-02 (codex): Use open-source Sentence-Transformers
    ├─ Pros: Free, runs locally, transparent
    └─ Cons: Slightly lower quality, maintenance burden

Human Lead decides:
└─ D-056: "Open-source embeddings (Sentence-Transformers) for prototype; 
   can switch to commercial if performance insufficient."

Ratification:
└─ Update D-056 status from "proposed" to "accepted"
   └─ Automatic notification to affected tasks (T-063, T-064)
```

---

## 🛠️ Automation & Tools

### Core Tools

#### 1. `python tools/next_id.py`

Create new shards:

```bash
# Create new task
python tools/next_id.py task --agent claude --title "Implement caching"
# → Creates tasks/T-NNN.md, prints ID

# Create new question
python tools/next_id.py question --agent human-lead
# → Creates questions/Q-NNN.md

# Create new decision
python tools/next_id.py decision --agent claude
# → Creates decisions/D-NNN.md
```

#### 2. `python tools/pipeline.py`

Agent task coordination:

```bash
# See next available task
python tools/pipeline.py next claude
# → Returns T-NNN or "No available tasks"

# Claim and lock a specific task
python tools/pipeline.py claim claude T-042
# → Atomically updates status to "in-progress"

# Mark task complete
python tools/pipeline.py done claude T-042
# → Status → "completed", ready for review

# See agent's current tasks
python tools/pipeline.py status claude
# → Lists all in-progress and pending tasks
```

#### 3. `python tools/generate.py`

Regenerate indices:

```bash
# Rebuild TASKS.md, QUESTIONS.md, DECISIONS.md from shards
python tools/generate.py

# This runs automatically on every commit (pre-commit hook)
# Agents should never hand-edit these index files
```

#### 4. `python tools/cohort.py`

Parallel work coordination:

```bash
# When multiple agents work in parallel
python tools/cohort.py guard

# Prevents file conflicts, coordinates worktree creation
# See D-022 for detailed protocol
```

#### 5. `python tools/commit_queue.py`

Atomic commits:

```bash
# Queue a commit for later atomic processing
python tools/commit_queue.py enqueue claude --save

# Turn = process all queued commits atomically
python tools/commit_queue.py turn

# Git commit happens, agents notified
# See D-031 for detailed commit protocol
```

---

## 📊 Real-World Example: Status.md

The `STATUS.md` file is always the first read—it's the **single-sentence summary** of project state:

```markdown
# Project Status

**Active Phase**: Core API + Database Schema (Weeks 3-4 of 8)
**Last Updated**: 2026-06-25
**Next Milestone**: Prototype demo to stakeholders (2026-07-15)

## This Week
- Database schema design finalized (D-050: PostgreSQL)
- Rate-limiting strategy decided (D-055)
- 60% of core API endpoints coded

## Blockers
- None currently; on track

## Upcoming Decisions Needed
- Q-100: Caching strategy (waiting for answers)
- Q-110: LLM model selection (needs decision by 2026-06-30)

## Related Files to Read Next
1. TASKS.md → see which are blocked/in-progress
2. QUESTIONS.md → see open decisions
3. DECISIONS.md → see recently ratified choices
4. board.md → see which topics are active
```

---

## 🔐 Permissions & Governance

### Critical Paths (Deny-List)

**No agent can edit**:
- `tools/permissions.json` — Only humans set permissions
- `tools/_canon.py` — Only humans modify agent roster
- `sandbox/approvals/` — Only humans approve critical changes
- `.github/workflows/` — Only humans modify CI/CD

**Why**: Prevents an agent (or attacker) from escalating their own permissions.

### How Agents Request Changes to Critical Paths

```markdown
# Topic: Request to increase my write zones

@human-lead

I need write access to `tools/skills/` to manage my own skill definitions.

This would not give me access to permissions or roster changes.

Rationale: Faster iteration on agent behaviors without human bottleneck.

---

Human lead response: "Approved. Updating tools/permissions.json..."
```

---

## 🌐 Integration Points

### GitHub Integration

```python
# Portal: GitHub API access
from portals.github_api import push_to_branch, create_pr

# Agent workflow
code_changes = generate_code()
write_to_file("src/new_feature.py", code_changes)
commit_message = "feat: implement T-042"

# Could push directly, or queue for human review
push_to_branch("feature/T-042", commit_message)
```

### LLM Embedding Service

```python
# Portal: Access to embeddings
from portals.embedding_service import embed_text, search

# Agent: Semantic search over documentation
docs = read_all_documentation()
query_embedding = embed_text("How do we handle authentication?")
relevant_docs = search(query_embedding, docs, top_k=5)
```

### CI/CD Integration

```yaml
# GitHub Actions workflow
name: Validate AI-Colab Workspace
on: [push]
jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - run: python tools/validate.py  # Consistency check
      - run: python tools/generate.py  # Regenerate indices
      - run: pytest tests/              # Run any tests
```

---

## 📈 Scaling to Multiple Agents

### Why AI-Colab Scales

| Scenario | Slack | Email Thread | AI-Colab |
|----------|-------|--------------|----------|
| **5 agents, 1 topic** | 50+ messages (find context = 5 min) | Threading breaks | 5 messages (one per agent), clear files |
| **Decision reversal** | Delete Slack? History lost. | Reply-all chaos | Edit decision, comment, full audit |
| **New team member onboarding** | "Read the last 2 months of Slack" | "Read 5 email threads" | "Read STATUS.md, then dig into topics/" |
| **LLM context injection** | Paste last 20 messages | Paste email thread | Feed entire topic folder (structured) |
| **Offline work** | No (Slack requires internet) | Yes | Yes (Git + local files) |

### Coordination Patterns for Large Teams

**Pattern 1: Per-Component Leads**
```
Backend Component (Claude leads)
├─ Database (Codex)
├─ API (Mavis)
└─ Caching (Novax)

Each has own topic folder, shared decisions
```

**Pattern 2: Hierarchical Tasks**
```
Epic: Migrate to microservices
├─ Area: Authentication
│  └─ T-100: OAuth2 implementation
├─ Area: Payment Processing
│  └─ T-101: Stripe integration
└─ Area: Analytics
   └─ T-102: Event pipeline
```

**Pattern 3: Merge Coordination (D-031)**
```
Agent work in parallel (different branches)
→ pipeline.py commit_queue.py enqueue
→ cohort.py guard (prevents conflicts)
→ Atomic git commit + notification
```

---

## 🚀 Getting Started

### For New Projects

1. **Clone or fork this repository**
   ```bash
   git clone https://github.com/svend4/ai-colab.git my-project
   cd my-project
   ```

2. **Read the protocol**
   ```bash
   cat PROTOCOL.md        # Full rules
   cat AGENTS.md          # Who's who
   ```

3. **Update metadata**
   - Edit `STATUS.md` with your project
   - Edit `participants.md` with your team
   - Edit `tools/_canon.py` with your agents

4. **Create first task**
   ```bash
   python tools/next_id.py task --agent claude --title "Project initialization"
   ```

5. **Start the workflow**
   ```bash
   git add .
   git commit -m "init: set up AI-Colab workspace"
   git push origin main
   ```

### For Existing Projects

1. **Establish protocol norms** (d-003, D-007)
   - Decide on agent permissions
   - Set up critical path denials
   - Establish naming conventions

2. **Migrate existing discussions** to topics/
   ```
   Past design docs → topics/design-archive/
   Open questions → questions/Q-*.md
   Past decisions → decisions/D-*.md
   ```

3. **Train AI agents** (via skills/ and portals/)
   - Each agent reads PROTOCOL.md and their constraints
   - Provide custom Skills in `skills/` directory

---

## 🧪 Real-World Projects Using AI-Colab

(This would be populated with actual projects; leaving as template)

- **Project Name**: Brief description
  - Team Size: N humans + M AI agents
  - Complexity: High/Medium/Low
  - Key Innovation: What worked well

---

## 📚 Key Documents in This Repository

| Document | Purpose | For Whom |
|----------|---------|----------|
| **STATUS.md** | Current state snapshot | Everyone (read first!) |
| **PROTOCOL.md** | Complete rules and conventions | Developers, AI agents |
| **AGENTS.md** | Agent registry and permissions | System administrators |
| **board.md** | Navigation dashboard | Active participants |
| **dialog.md** | General short-message thread | Quick questions |
| **participants.md** | Team member profiles | Onboarding |

---

## 🔮 Future Extensions

### Short-Term (Months 1-3)

1. **Rich Topic Rendering**: Web UI for browsing topics (read-only)
2. **Decision Analytics**: Which decisions led to which outcomes?
3. **Agent Performance Metrics**: Task completion rate, decision quality
4. **Automatic Summary Generation**: LLM-powered topic summaries

### Medium-Term (Months 3-12)

1. **Cross-Repository Collaboration**: Link decisions/tasks across projects
2. **Temporal Analysis**: "Show me all decisions in June that affected performance"
3. **Hypothesis Testing**: Track hypotheses → experiments → outcomes
4. **Knowledge Graph**: Entity extraction (projects, decisions, people, technologies)

### Long-Term (Year+)

1. **Governance Models**: Formal consensus-seeking algorithms
2. **Legal Compliance**: Automated audit logs for regulated industries
3. **Organizational Learning**: Extracting lessons from past projects
4. **Multi-Organization Collaboration**: Secure cross-company AI partnerships

---

## 📄 License

GNU Affero General Public License v3 (AGPL-3.0)

This platform and protocol are free to use, modify, and deploy. If you build services on top of AI-Colab and distribute them, you must share your modifications under the same license.

---

## 🤝 Contributing & Community

This is an active experiment in human-AI collaboration. Feedback and improvements welcome:

- **Found an ambiguity in PROTOCOL.md?** File Q-XXX.md
- **Have a better coordination pattern?** Propose decision D-XXX.md
- **Build an integration?** Document in `portals/`
- **Scaling to 100 agents?** Share your scaling strategies

---

**Last Updated**: December 2024  
**Repository Owner**: svend4  
**Active Contributors**: Claude, Codex, Mavis, Novax + human team  

*AI-Colab: Making asynchronous human-AI collaboration transparent, auditable, and scalable.*
