# Research: sources/bpf-next/security/apparmor/include/procattr.h

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/include/procattr.h`
Purpose: `/proc/<pid>/attr` interface declarations.

Important symbols/configuration: `aa_getprocattr()` and `aa_setprocattr_changehat()`.

Dependencies/integration: ties userland procattr writes/reads to label formatting and hat transitions.

Risks: no implementation shown here, so semantics must be checked elsewhere before drawing conclusions.

Study notes: `changehat` has a dedicated procattr setter entry point.
