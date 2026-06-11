# Research: sources/binutils-gdb/gdb/features/rs6000/powerpc-603.c

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-603.c`
Generated PowerPC 603/603e description with core, FPU, OEA, and `603`-specific MMU/cache lookup registers like `dmiss`, `dcmp`, `hash1`, `hash2`, `imiss`, `icmp`, `rpa`. It is a straightforward composition over the common classic PowerPC base. Main study note is that these added regs are exactly the sort of implementation-specific state a low-level kernel/debug stub would need to expose for fault analysis.
