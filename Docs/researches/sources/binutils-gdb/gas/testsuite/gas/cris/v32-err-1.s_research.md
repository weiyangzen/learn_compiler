# Research: sources/binutils-gdb/gas/testsuite/gas/cris/v32-err-1.s

Source group: `group-000223-30a8f31132f2`
Grouped report: `Docs/researches/groups/group-000223-30a8f31132f2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/cris/v32-err-1.s`
Purpose: large negative suite proving v32-only mnemonics/operands are not accepted under `--march=v0_v10`. It covers `acr`, `addc`, `addo`, `lapc`, `addoq`, `bas*`, `bsb/bsr`, `fidx*`, `jas*`, `mcp`, v32 special registers, `rfe/rfg/rete/retn`, `ssb`, `sfe`, `halt`, and `rfn`. Study note: some lines intentionally parse symbols like `$acr`/`$srp` as ordinary symbols, showing the difference between parser acceptance and actual v32 operand recognition.
