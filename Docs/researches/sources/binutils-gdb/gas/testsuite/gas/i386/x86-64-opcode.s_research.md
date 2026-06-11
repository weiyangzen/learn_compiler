# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-opcode.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-opcode.s`
Purpose: large hand-authored encoding reference for many x86-64 instructions. Important items: comments document expected prefixes/opcodes; covers control transfer, MOV/segment moves, LFS/LGS/LSS, MOVNTI, LOOP/JRCXZ, integer divide/mul, SSE conversions, MOVD/MOVQ, stack/system instructions, `xchg`, `.insn` immediate forms, and more. Integration role: canonical encoding regression corpus. Risks/study notes: extremely high-value study file because it explains why each prefix appears; treat it as an opcode cookbook.
