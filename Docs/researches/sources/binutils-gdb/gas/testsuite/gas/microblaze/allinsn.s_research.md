# Research: sources/binutils-gdb/gas/testsuite/gas/microblaze/allinsn.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/microblaze/allinsn.s`
MicroBlaze all-instruction smoke test for a set of newer or special opcodes (`lbur`, `lhur`, `lwr`, `swapb`, `bsefi`, etc.) plus special-register writes via `mts`. Each symbol is exposed with `.global`, making disassembly/object inspection easier; risk is minimal functional context, but it is useful for checking that GAS accepts and emits each mnemonic/register form.
