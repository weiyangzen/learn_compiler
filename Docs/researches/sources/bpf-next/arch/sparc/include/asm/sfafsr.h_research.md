# Research: sources/bpf-next/arch/sparc/include/asm/sfafsr.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/sfafsr.h`
Purpose: definitions for Spitfire asynchronous fault status/error registers and trap-state packing. It provides bit masks/shifts for AFSR, UDB error bits, encoded `SFSTAT_*` trap arguments, ESTATE error enable bits, and trap type IDs. Integration is with machine-check/asynchronous fault handlers; risk is that these packed formats are consumed by assembly/C handoff code and must match exactly.
