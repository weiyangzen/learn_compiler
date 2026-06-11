# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/power4_32.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/power4_32.s`
Purpose: 32-bit POWER4 opcode coverage. Symbols/config: `lwz/stw` displacement boundaries, `attn`, CR mask forms, `dcbz/dcbzl/dcbt`. Integration role: confirms opcode enablement and immediate range acceptance in 32-bit mode. Risks/study: compare with `power4.s` to separate pure opcode tests from relocation-heavy content.
