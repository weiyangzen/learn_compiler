# Research: sources/binutils-gdb/gas/testsuite/gas/iq2000/yield0.s

Source group: `group-000251-59885864d338`
Grouped report: `Docs/researches/groups/group-000251-59885864d338_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/iq2000/yield0.s`
Purpose: comprehensive warning test for yield-class instructions appearing in branch delay slots after `beq`. Dependencies/integration: comments state GAS should warn; the file enumerates many candidate yield instructions (`sleep`, `luc*`, `mfc*`, `rb`, `wx*`, `syscall`, etc.). Risks/study notes: breadth is the key; warning classification likely comes from mnemonic tables, so omissions here would hide table bugs.
