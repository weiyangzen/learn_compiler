# Research: sources/binutils-gdb/gas/testsuite/gas/nds32/to-16bit-v3.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/nds32/to-16bit-v3.s`
Purpose: additional 16-bit compression coverage for immediate/logical/multiply variants. Symbols/config: `andi`, `movi`, `subri`, `nor`, `mul`, `xor`, `and`, `or`. Integration role: checks more opclasses and low/high register subsets for compressed encoding eligibility. Risks/study: register choice (`$r0` vs `$r7/$r19`) is intentional.
