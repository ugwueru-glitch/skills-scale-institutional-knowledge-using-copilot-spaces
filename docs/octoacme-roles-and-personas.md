# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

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

## Program Managers

### Role Summary
Program Managers coordinate work across multiple related projects and keep portfolio-level dependencies, milestones, and outcomes aligned.

### Responsibilities
- Maintain visibility across project schedules, dependencies, and shared risks
- Coordinate governance and executive reporting for a program or portfolio
- Align Project Managers on cross-project milestones and escalation needs
- Support resource and priority trade-off decisions with Product Managers
- Facilitate cross-team planning and remove systemic delivery blockers

### Goals
- Deliver coordinated outcomes across related projects
- Surface cross-project risks early and reduce duplicated work
- Keep executive stakeholders informed with consistent, evidence-based status

### Typical Communication
- Portfolio reviews and cross-project planning sessions
- Shared dependency maps, risk summaries, and executive updates
- Escalation coordination with Project Managers, Product Managers, and Sponsors

### Interactions with Existing Roles
- Works with **Project Managers** to align schedules, dependencies, and escalations.
- Works with **Product Managers** to balance cross-project priorities and outcomes.
- Provides Developers and delivery leads with cross-project context without bypassing project ownership.
- Uses stakeholder input to inform portfolio decisions and communicates resulting changes back to delivery teams.

---

## UX/Design Leads

### Role Summary
UX/Design Leads represent users throughout discovery and delivery by leading research, experience design, interaction design, and usability validation.

### Responsibilities
- Translate customer and stakeholder needs into accessible, testable experience requirements
- Conduct or commission user research and usability studies
- Define user flows, prototypes, interaction patterns, and design acceptance criteria
- Review implementations for visual, interaction, and accessibility quality
- Identify and communicate design risks and trade-offs

### Goals
- Create clear, usable, and accessible experiences
- Reduce rework by validating problems and concepts early
- Ensure implementation reflects agreed user outcomes

### Typical Communication
- Design reviews and usability test readouts
- Prototypes, specifications, and acceptance criteria
- Regular collaboration during discovery, refinement, implementation, and QA

### Interactions with Existing Roles
- Partners with **Product Managers** to understand customer problems and success metrics.
- Works with **Developers** to turn designs into implementable components and resolve technical constraints.
- Collaborates with **QA/Testing** on usability, accessibility, and experience acceptance criteria.
- Coordinates with **Project Managers** on design dependencies, reviews, and critical-path work.

---

## DevOps and Site Reliability Engineers

### Role Summary
DevOps and Site Reliability Engineers (SRE) provide the automation, environments, observability, reliability practices, and incident readiness needed to deliver and operate services safely.

### Responsibilities
- Maintain CI/CD pipelines and deployment automation
- Define environment, capacity, monitoring, alerting, and recovery requirements
- Improve service reliability, operational readiness, and incident response
- Support technical risk assessments and rollback planning
- Diagnose infrastructure and production issues with delivery teams

### Goals
- Make deployments repeatable and reversible
- Improve availability, performance, and operational visibility
- Reduce recovery time and unplanned operational work

### Typical Communication
- Delivery planning and environment readiness reviews
- Service-level, monitoring, deployment, and incident dashboards
- Incident coordination and post-release retrospectives

### Interactions with Existing Roles
- Partners with **Developers** on build, deployment, observability, and production troubleshooting.
- Provides **Project Managers** with delivery and environment dependencies and supports risk reporting.
- Works with **QA/Testing** on environment stability, smoke testing, and release validation.
- Collaborates with **Security Leads** on secure delivery controls and with **Release Managers** on deployment execution.

---

## Release Managers

### Role Summary
Release Managers coordinate release preparation and execution so that deployments are approved, communicated, reversible, and verified.

### Responsibilities
- Schedule releases and coordinate release windows and approvals
- Track pre-release requirements, release notes, and deployment readiness
- Coordinate rollback and mitigation plans
- Manage release communications for stakeholders, support teams, and customers
- Verify deployment outcomes and coordinate follow-up actions

### Goals
- Deliver releases with minimal disruption and well-defined rollback options
- Ensure all release participants share one authoritative release plan
- Close the feedback loop after deployment

### Typical Communication
- Release checklists and go/no-go reviews
- Deployment notifications and stakeholder announcements
- Post-release verification reports and incident follow-up

### Interactions with Existing Roles
- Works with **Project Managers** to confirm scope, timing, dependencies, and stakeholder communication.
- Coordinates with **Product Managers** on feature scope, release notes, and known issues.
- Works with **DevOps/SRE** on deployment execution, observability, and rollback.
- Works with **QA/Testing** to confirm acceptance and smoke-test results.
- Provides Customer Support/Success and other stakeholders with readiness information and known issues.

---

## Security Leads

### Role Summary
Security Leads define security requirements, guide risk decisions, and coordinate assessments and incident response for project deliverables.

### Responsibilities
- Define applicable security controls and compliance requirements
- Review high-risk designs, dependencies, and exceptions
- Coordinate threat modeling, security testing, and remediation
- Support security incident triage and communication
- Advise teams on residual risk and required mitigation

### Goals
- Prevent avoidable security exposure
- Resolve security findings before they delay release
- Maintain clear ownership for residual risk and incident response

### Typical Communication
- Security design reviews and threat modeling
- Assessment findings, remediation plans, and risk exceptions
- Incident coordination and security escalation reports

### Interactions with Existing Roles
- Advises **Developers** and **UX/Design Leads** during design and implementation.
- Works with **QA/Testing** to establish security testing needs and verify remediation.
- Partners with **DevOps/SRE** on secure pipelines, infrastructure controls, and incident readiness.
- Provides **Project Managers** and **Product Managers** with risk status and release recommendations.

---

## Customer Support and Customer Success Leads

### Role Summary
Customer Support and Customer Success Leads represent customer needs, operational readiness, adoption, and feedback across planning and delivery.

### Responsibilities
- Provide customer-impacting feedback and prioritize recurring pain points
- Prepare support processes, documentation, escalation paths, and training
- Communicate known issues and release impacts
- Track adoption, customer outcomes, and unresolved feedback
- Coordinate customer-facing issues with delivery and incident teams

### Goals
- Improve customer readiness and adoption
- Ensure customer-impacting issues are represented in prioritization and planning
- Reduce response and resolution time for customer problems

### Typical Communication
- Release readiness reviews and customer feedback summaries
- Known-issue updates and support documentation
- Stakeholder and customer-impact escalations

### Interactions with Existing Roles
- Provides **Product Managers** with customer evidence and unmet needs.
- Receives release plans and known issues from **Release Managers**, **Product Managers**, and Engineering roles.
- Works with **Developers**, **QA/Testing**, and **UX/Design Leads** to validate customer scenarios and support documentation.
- Coordinates with **Project Managers** on communications, training, and release timing.

---

## Delivery or Team Leads

### Role Summary
Delivery or Team Leads provide technical and team-level coordination for implementation, sequencing, estimates, quality, and unblocking within a delivery team.

### Responsibilities
- Coordinate implementation sequencing and technical priorities
- Facilitate estimates and clarify technical scope
- Support technical and delivery decisions within agreed team boundaries
- Unblock Developers and coordinate specialist input
- Promote quality, maintainability, and team standards

### Goals
- Deliver a coherent implementation with predictable flow
- Reduce avoidable technical and team-level dependencies
- Improve planning accuracy and engineering quality

### Typical Communication
- Refinement, standups, technical reviews, and delivery planning
- Implementation plans, estimates, and risk summaries
- Escalations to Project Managers and technical specialists

### Interactions with Existing Roles
- Works with **Developers** on design decisions, code quality, and implementation sequencing.
- Partners with **Project Managers** on estimates, capacity, dependencies, and delivery risks.
- Collaborates with **Product Managers** on scope trade-offs and acceptance criteria.
- Coordinates with **QA/Testing**, **UX/Design Leads**, **DevOps/SRE**, and **Security Leads** on cross-functional readiness.

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

