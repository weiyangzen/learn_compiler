# Research: sources/binutils-gdb/gas/testsuite/gas/xgate/all_insns.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/xgate/all_insns.s`
Purpose: broad positive opcode coverage for XGATE ISA. Important symbols: `_start`, many sequential labels `L0...L106`, `END_CODE`; covers arithmetic, branches, bitfield ops, loads/stores, shifts, control transfers, semaphore ops, and register transfers. Dependencies/integration: exercises the XGATE opcode parser and encoder across immediate, symbol, and addressing variants. Risks/study: strong breadth but little explicit negative/range testing; useful master syntax catalog.
