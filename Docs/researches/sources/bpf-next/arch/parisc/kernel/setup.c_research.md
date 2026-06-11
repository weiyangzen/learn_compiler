# Research: sources/bpf-next/arch/parisc/kernel/setup.c

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/setup.c`
- Purpose/integration: Main PA-RISC boot setup path after early assembly; parses firmware boot args, initializes memory/cache/paging/PDC state, registers resources and CPUs, and then hands off to the generic kernel.
- Key symbols/deps/risks/study notes: `setup_cmdline()`, `setup_arch()`, `parisc_init()`, `start_parisc()` depend on `PAGE0`, PDC, memory inventory, topology, LED/chassis helpers, and `start_kernel()`. Study the split between `start_parisc()` early pre-MM bring-up and `setup_arch()` later generic-boot integration; visible risk is that `parisc_init_resources()` failures are printed/returned but `parisc_init()` does not branch on that return.
