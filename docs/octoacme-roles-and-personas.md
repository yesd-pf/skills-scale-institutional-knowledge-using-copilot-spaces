# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises. Assign specialist roles based on project needs; not every project requires a dedicated person for each role.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## Engineering / Technical Leads

### Role Summary
Engineering or Technical Leads guide technical direction and coordinate implementation so the solution meets product needs and quality expectations.

### Responsibilities
- Guide architecture and technical design decisions
- Coordinate implementation across Developers and identify technical dependencies
- Surface feasibility constraints, trade-offs, and technical risks early
- Support code quality, testability, and technical readiness

### Goals
- Deliver a coherent, maintainable technical solution
- Resolve technical dependencies and risks before they block delivery
- Keep implementation aligned with product outcomes and acceptance criteria

### Typical Communication
- Technical design discussions and code reviews with Developers
- Feasibility and dependency updates with the Product Manager (PdM) and Project Manager (PM)
- Technical risks and readiness updates during planning and delivery

### Collaboration with Existing Roles
- Partners with Developers on design, implementation, testing, and reviews; the role guides technical decisions without replacing the Developers' implementation ownership.
- Works with the PdM to understand product requirements and explain technical trade-offs.
- Keeps the PM informed about estimates, dependencies, and risks that affect milestones or scope.
- Coordinates with QA/Testing on testability and technical quality risks.

---

## UX / Product Designers and Researchers

### Role Summary
UX or Product Designers and Researchers investigate user needs and shape and validate usable product experiences. Depending on project scope, design and research may be handled by one person or separate specialists.

### Responsibilities
- Plan and conduct user research or usability validation
- Create and maintain user flows, interaction designs, and visual specifications
- Identify accessibility and usability considerations
- Share validated user needs and design decisions with the delivery team

### Goals
- Ensure solutions address user needs and are understandable and usable
- Find usability issues early enough to inform product and implementation decisions
- Make designs clear and feasible to build and validate

### Typical Communication
- Research findings and design reviews with the PdM and stakeholders
- Design specifications and handoffs with Developers
- Usability and accessibility considerations with QA/Testing

### Collaboration with Existing Roles
- Works with the PdM to connect user research and design choices to product goals and priorities.
- Coordinates with the PM on research, review, and design milestones and dependencies.
- Partners with Developers to assess feasibility, explain design intent, and resolve implementation questions.
- Collaborates with QA/Testing to define usability and accessibility checks and validate acceptance criteria.
- Shares relevant findings with stakeholders while respecting research participants' privacy.

---

## Security and Privacy Leads

### Role Summary
Security and Privacy Leads advise teams on security and privacy requirements, risks, and mitigations throughout the project lifecycle.

### Responsibilities
- Identify applicable security and privacy requirements and review proposed designs
- Assess security and privacy risks and recommend mitigations
- Advise on secure development, data handling, and verification practices
- Escalate material risks through established security and incident channels

### Goals
- Address security and privacy risks early and proportionately
- Help the team meet applicable requirements without avoidable late-stage rework
- Ensure risks and residual decisions are visible to accountable stakeholders

### Typical Communication
- Risk and requirement reviews with the PM, PdM, and Engineering / Technical Lead
- Control and verification guidance with Developers and QA/Testing
- Escalations through the organization's security and privacy channels

### Collaboration with Existing Roles
- Advises the PdM on security and privacy requirements that affect product scope or user data.
- Works with the Engineering / Technical Lead and Developers to review designs and implement mitigations.
- Partners with QA/Testing to identify appropriate security and privacy verification.
- Informs the PM of risks, dependencies, and escalations that may affect delivery; follows the security incident process when an incident occurs.
- Helps the team engage relevant stakeholders or security contacts without taking over their approval or incident-response responsibilities.

---

## Data / Analytics Leads

### Role Summary
Data or Analytics Leads help teams define how to measure project outcomes and ensure the data used to assess them is useful and reliable.

### Responsibilities
- Translate success metrics into measurement and instrumentation requirements
- Advise on event definitions, data quality, and analysis approaches
- Validate that agreed measures can be collected and interpreted
- Report findings and limitations to inform product decisions

### Goals
- Make project outcomes measurable using trustworthy data
- Help teams identify and address measurement gaps early
- Provide evidence that supports product learning and prioritization

### Typical Communication
- Metric and analysis discussions with the PdM
- Instrumentation requirements with Developers and the Engineering / Technical Lead
- Measurement dependencies and findings with the PM and stakeholders

### Collaboration with Existing Roles
- Aligns with the PdM on success metrics, interpretation, and how findings inform product decisions.
- Coordinates with Developers and the Engineering / Technical Lead on instrumentation feasibility and data collection.
- Works with QA/Testing to verify that measurement events and reporting behave as intended.
- Shares dependencies and progress with the PM, and communicates relevant findings to stakeholders with appropriate context and limitations.

---

## Operations / Site Reliability (SRE) Leads

### Role Summary
Operations or Site Reliability Engineering (SRE) Leads advise on service reliability and operational readiness for releases and ongoing support.

### Responsibilities
- Define or advise on reliability, observability, and capacity requirements
- Review operational risks and readiness, including monitoring and rollback considerations
- Coordinate handoff and operational support expectations for releases
- Contribute to incident readiness and learning from operational issues

### Goals
- Ensure services can be operated and supported reliably after release
- Identify operational risks before they affect customers
- Make ownership and response expectations clear at handoff

### Typical Communication
- Readiness and release planning with the PM and Developers
- Monitoring, reliability, and capacity discussions with the Engineering / Technical Lead
- Operational checks with QA/Testing and support stakeholders

### Collaboration with Existing Roles
- Partners with Developers and the Engineering / Technical Lead on reliability design, observability, and remediation of operational risks.
- Coordinates with QA/Testing on smoke tests and operational verification.
- Works with the PM to plan release dependencies, handoffs, and risk communication.
- Advises the PdM on customer impact and operational trade-offs that may affect product priorities.
- Coordinates with stakeholders and support teams on ownership and response expectations; works within the existing release and incident processes.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

