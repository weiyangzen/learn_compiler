# Research: sources/gcc/SECURITY.txt

## Purpose
`sources/gcc/SECURITY.txt` is GCC's security reporting and scope policy. It defines what the project treats as a security bug, separates in-scope and out-of-scope vulnerability classes across compiler components and runtime libraries, and documents the public versus private reporting paths. The file is normative process documentation rather than executable code, but it materially affects triage, embargo handling, and which reports should be sent upstream versus elsewhere.

## Important APIs/Data Structures
- The main logical structure is section-based:
  - compiler drivers, programs, `libgccjit`, and support libraries
  - language runtime libraries
  - diagnostic libraries
  - plugins
  - security features implemented in GCC
  - public and private reporting procedures
- Named library sets function as policy groupings, especially the explicit runtime-library list (`libada`, `libatomic`, `libstdc++`, `libgomp`, and others).
- The contact list for private reporting is an operational data structure: downstream security teams at Red Hat, SUSE, and AdaCore are the designated private intake points.

## Control Flow
The document's decision flow starts by asking whether an issue is actually security-relevant. For compiler drivers and compilation support code, the baseline assumption is that compiling untrusted input can execute code or consume resources, so sandboxing is the caller's responsibility. A compiler bug becomes a potential security issue only when trusted, standards-conforming input yields vulnerable machine code or serious semantic breakage.

For runtime libraries, the flow is different: because those libraries are shipped for broad runtime use, memory corruption, information disclosure, overflows, exploitable crashes, and service-breaking faults may qualify as security issues. The text then narrows scope again by excluding diagnostic libraries and user-supplied plugin code from security treatment.

Finally, the reporting path branches by disclosure need. Public issues go straight to GCC Bugzilla. Private issues are explicitly not accepted in Bugzilla and should instead go to one downstream security team, which then coordinates embargo handling, severity, and possible CVE assignment.

## Dependencies
- Depends on the GCC project's issue-management process and Bugzilla instance.
- Depends on downstream distribution security teams for private intake and coordinated disclosure.
- References project-internal library boundaries and some external upstream ownership distinctions, especially for runtime libraries not primarily maintained in GCC.

## Integration Points
- Integrates with GCC bug triage by determining whether a report belongs in public Bugzilla, should be privately coordinated, or should be redirected to another upstream.
- Integrates with release/security workflows through embargo and CVE coordination handled by downstream teams.
- Integrates with contributor expectations by clarifying that plugins, sanitizers, and hardening-feature coverage gaps are generally not treated as GCC security vulnerabilities.
- Provides operational guidance for users embedding `libgccjit` or compiling untrusted code, explicitly pushing sandboxing to deployment environments.

## Risks
- Because the document draws strong scope boundaries, stale or ambiguous wording can cause under-reporting of legitimate issues or public disclosure of reports that should have been coordinated privately.
- The runtime-library ownership caveat creates routing risk: reporters may send issues to GCC when another upstream is the correct maintainer, delaying fixes.
- The policy relies on nuanced distinctions between compiler miscompilation, performance regressions, and security impact; inconsistent interpretation could produce triage churn.
- Contact information is a maintenance risk for policy docs, since outdated email aliases would directly impair private reporting.

## Test/Build Signals
- There are no build targets or executable tests in this file.
- Operational signals are process-oriented: a correct workflow means public reports land in GCC Bugzilla and private reports go to one listed downstream team.
- The document itself signals expected security posture boundaries: sandboxing of untrusted compilation inputs, limited security coverage for diagnostic tooling, and broader scrutiny for runtime libraries.
