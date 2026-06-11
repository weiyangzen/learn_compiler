# Research: sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh3.s

Source group: `group-000266-33c6b0a9396e`
Grouped report: `Docs/researches/groups/group-000266-33c6b0a9396e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh3.s`
- Purpose: generated positive test for the full `sh3` architecture, layering SH3 MMU-capable instructions on top of `sh3-nommu`.
- Important symbols/configuration: `.section .text`, label `sh3:`, one architecture-native addition `ldtlb`, then a long inherited list including the `sh3-nommu` system-register instructions.
- Dependencies: same generator pipeline from `sh-opc-gen-as.pl` and `opcodes/sh-opc.h`; the architecture ancestry recorded in comments is part of the visible specification.
- Integration role: validates that GAS enables the TLB-management instruction for `sh3` while preserving the broader inherited instruction set.
- Risks and study notes: this file is almost entirely inheritance, so regressions often come from architecture classification in opcode tables rather than assembly syntax here. The key distinction from `sh3-nommu.s` is MMU/TLB presence, represented only by `ldtlb`.
