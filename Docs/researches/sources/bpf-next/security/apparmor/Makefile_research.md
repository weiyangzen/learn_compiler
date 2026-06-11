# Research: sources/bpf-next/security/apparmor/Makefile

Source group: `group-004191-6596a60a354d`
Grouped report: `Docs/researches/groups/group-004191-6596a60a354d_research.md`

## `sources/bpf-next/security/apparmor/Makefile`
- Purpose: builds the AppArmor LSM and generates several derived name tables used by the subsystem.
- Important symbols/configuration: `apparmor-y` object list; optional `crypto.o`; KUnit test object; generator commands `cmd_make-af`, `cmd_make-sock`, `cmd_make-caps`, `cmd_make-rlim`; generated headers `capability_names.h`, `rlim_names.h`, `net_names.h`.
- Dependencies/integration: consumes kernel UAPI headers and AppArmor Makefile recipes to synthesize lower-case string tables and mask macros for securityfs/introspection/policy handling.
- Risks/study notes: sed-based code generation is format-sensitive to upstream header layout. Generated rlimit mapping is architecture-sensitive and directly affects policy load semantics.
