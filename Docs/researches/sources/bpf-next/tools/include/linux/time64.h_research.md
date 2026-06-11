# Research: sources/bpf-next/tools/include/linux/time64.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/linux/time64.h`
Purpose: time unit constants.

Important symbols/configuration: `MSEC_PER_SEC`, `NSEC_PER_SEC`, `FSEC_PER_SEC`, etc.

Dependencies/integration: lightweight replacement for kernel time constants in tools.

Risks/study notes: plain macros only; suffix choice (`L` vs `LL`) matters for overflow behavior.
