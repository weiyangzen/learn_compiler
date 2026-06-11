# Research: sources/bpf-next/arch/x86/kernel/cpu/debugfs.c

Source group: `group-000924-ca0f5f366778`
Grouped report: `Docs/researches/groups/group-000924-ca0f5f366778_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/debugfs.c`
- Purpose: exposes x86 topology and per-CPU debug state under debugfs.
- Important symbols: `cpu_debug_show()`, `dom_debug_show()`, `dfs_cpu_ops`, `dfs_dom_ops`, and `cpu_init_debugfs()`.
- Output surface: creates `topo/domains` summarizing topology-domain shifts and sizes, plus `topo/cpus/<id>` files showing online state and cached topology identifiers such as APIC IDs, package/die/core IDs, LLC/L2 IDs, AMD node IDs, and global package/thread counts.
- Dependencies: uses `arch_debugfs_dir`, `cpu_info` per-CPU storage, topology helpers like `get_topology_cpu_type_name()`, and `x86_topo_system` domain metadata.
- Integration role: strictly observational; it reflects the results produced by CPU discovery/topology code in `common.c` and `cacheinfo.c`.
- Risks: low functional risk, but values are only as accurate as upstream topology parsing and may show uninitialized state when `cpu_info.initialized` is false.
- Study notes: useful as a runtime verification aid when tracing how topology IDs derived in the CPU init path surface to user-visible diagnostics.
