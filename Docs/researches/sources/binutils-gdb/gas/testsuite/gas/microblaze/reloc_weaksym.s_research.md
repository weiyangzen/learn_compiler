# Research: sources/binutils-gdb/gas/testsuite/gas/microblaze/reloc_weaksym.s

Source group: `group-000258-ed1e3b075ab1`
Grouped report: `Docs/researches/groups/group-000258-ed1e3b075ab1_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/microblaze/reloc_weaksym.s`
MicroBlaze weak-vs-strong symbol resolution test: `test_start` is declared weak-ext and aliased to `__def_start`, while `test_start_strong` is a strong alias. `main` calls both, so GAS/linker-facing integration is symbol binding/alias relocation emission; risk is dependence on later test harness/link inspection to prove weak binding behavior.
