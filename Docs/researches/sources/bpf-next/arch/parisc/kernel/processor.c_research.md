# Research: sources/bpf-next/arch/parisc/kernel/processor.c

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/processor.c`
- Purpose/integration: CPU discovery and per-CPU bring-up logic; fills `boot_cpu_data`, claims processor devices via `parisc_driver`, initializes FP state and topology, and emits `/proc/cpuinfo` content.
- Key symbols/deps/risks/study notes: `processor_probe()`, `collect_boot_cpu_data()`, `init_per_cpu()`, `show_cpuinfo()`, `processor_init()` depend on PDC/PAT firmware calls, topology helpers, per-CPU `cpu_data`, cache reporting, and `register_parisc_driver()`. Visible risks are mostly bring-up fragility: heavy reliance on PAT/PDC invariants with `BUG_ON()`, and mixed boot/runtime state mutations (`boot_cpu_data.cpu_count`, topology, present CPUs) that must stay consistent across SMP and non-SMP builds.
