# Research: sources/bpf-next/arch/parisc/kernel/topology.c

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/topology.c`
- Purpose/integration: Populates generic CPU topology from PA-RISC CPU location metadata and registers CPU devices.
- Key symbols/deps/risks/study notes: `store_cpu_topology()` and `init_cpu_topology()` depend on `cpu_topology[]`, per-CPU `cpu_data`, `register_cpu()`, and sibling-mask helpers. The mapping is intentionally simple: `core_id` and `package_id` are inferred from `cpu_loc`, so it may not model more complex topologies beyond what firmware exposes here.
