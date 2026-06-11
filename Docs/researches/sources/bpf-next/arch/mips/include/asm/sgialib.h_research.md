# Research: sources/bpf-next/arch/mips/include/asm/sgialib.h

Source group: `group-000782-28e18359cf15`
Grouped report: `Docs/researches/groups/group-000782-28e18359cf15_research.md`

## `sources/bpf-next/arch/mips/include/asm/sgialib.h`
- Purpose: SGI ARCS firmware helper API exposed to the kernel.
- Key symbols: globals `romvec`, `prom_flags`, PROM flag bits, console/file/env APIs (`prom_getchar`, `ArcRead`, `ArcWrite`, `ArcGetEnvironmentVariable`, etc.), memory-descriptor traversal, and PROM boot helpers.
- Dependencies/integration/risk: depends on `sgiarcs.h` type definitions and firmware vector calling conventions. Risk is firmware ABI coupling: these declarations assume the ARCS vector model and memory descriptor formats.
