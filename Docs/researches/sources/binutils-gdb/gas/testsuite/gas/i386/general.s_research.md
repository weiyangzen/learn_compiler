# Research: sources/binutils-gdb/gas/testsuite/gas/i386/general.s

Source group: `group-000237-b924295a2fc2`
Grouped report: `Docs/researches/groups/group-000237-b924295a2fc2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/general.s`
- Purpose: catch-all parser/encoder regression file for classic i386 instructions, prefixes, addressing modes, code16/code32 mode switches, x87 oddities, and implicit operand behavior.
- Important symbols/config: `.psize 0`; many local labels; `.code16`, `.code16gcc`, `.code32`; segment overrides; far jumps/calls; I/O instructions; x87 instructions marked by comments as warning-prone; branch and stack-operation defaults under `code16gcc`; alignment at end.
- Dependencies/integration: broad dependency on nearly every part of GAS i386 parsing: reloc expressions, address-size/operand-size defaults, far control transfers, suffix inference, segment-register moves, and instruction legality under mode changes.
- Risks/study notes: this is a dense compatibility corpus. The comments are important because they document intended warning/legality distinctions even though expected diagnostics are not shown here.
