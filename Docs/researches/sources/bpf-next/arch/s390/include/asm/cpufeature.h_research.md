# Research: sources/bpf-next/arch/s390/include/asm/cpufeature.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/cpufeature.h`
Purpose/role: central feature-number enum plus convenience predicates for notable s390 facilities (`BEAR`, `EDAT`, `GS`, `VX`, `SIE`, etc.). `cpu_have_feature()` exposes a generic numbered-feature interface.

Dependencies/integration: most helpers are thin aliases over `test_facility()`. Study note: this mixes abstract feature indices (`S390_CPU_FEATURE_*`) with direct facility-bit helpers; callers need to know which namespace they are using.
