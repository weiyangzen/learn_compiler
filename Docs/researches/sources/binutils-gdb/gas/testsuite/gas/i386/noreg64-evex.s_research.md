# Research: sources/binutils-gdb/gas/testsuite/gas/i386/noreg64-evex.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/noreg64-evex.s`
Purpose: EVEX-forced subset of implicit/memory-operand arithmetic and CRC/shift instructions in 64-bit mode. Important symbols/config: macro `pfx` prepends `{evex}`, `_start`; integration role: checks EVEX pseudo-prefix interaction with otherwise legacy mnemonics; risks/study notes: interesting because many listed instructions are not normally thought of as EVEX encodable.
