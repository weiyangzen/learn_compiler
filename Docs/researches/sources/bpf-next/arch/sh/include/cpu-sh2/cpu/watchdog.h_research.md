# Research: sources/bpf-next/arch/sh/include/cpu-sh2/cpu/watchdog.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/cpu-sh2/cpu/watchdog.h`
- Purpose/key symbols: SH-2 watchdog register map, reset CSR helpers, and the odd read/write address split for WTCNT/RSTCSR.
- Dependencies/integration/risks: Integrates with generic SH watchdog front-end. The comments highlight hardware irregularity; access width/addressing must be handled exactly.
