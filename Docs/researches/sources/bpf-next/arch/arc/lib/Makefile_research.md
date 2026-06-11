# Research: sources/bpf-next/arch/arc/lib/Makefile

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/lib/Makefile`
This Makefile selects ARC optimized libc-style assembly implementations by ISA and alignment capability. Common objects include `memcmp`, `strlen`, etc.; `memcpy`/`memset`/`strcmp` variants switch between ARCompact and ARCv2, and unaligned-memory-enabled ARCv2 selects `memcpy-archs-unaligned.o`. Integration role is providing exported fast-path primitives referenced by the rest of the kernel and by `arcksyms.c`. Risk: wrong config selection changes semantics/performance for all callers.
