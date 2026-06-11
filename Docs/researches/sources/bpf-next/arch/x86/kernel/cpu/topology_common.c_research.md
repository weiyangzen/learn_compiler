# Research: sources/bpf-next/arch/x86/kernel/cpu/topology_common.c

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/topology_common.c`
Owns generic x86 CPU-topology parsing and system-wide topology state. Key symbols are exported globals `x86_topo_system`, `__amd_nodes_per_pkg`, `__cpu_primary_thread_mask`, plus the parsing pipeline `parse_topology()`, `cpu_parse_topology()`, `cpu_init_topology()`, and ID finalization in `topo_set_ids()`. It depends on CPUID helpers, APIC ID readers, vendor-specific hooks such as `cpu_parse_topology_amd()`/`cpu_parse_topology_ext()`, and compile-time gates like `CONFIG_SMP`, `CONFIG_X86_LOCAL_APIC`, `CONFIG_CPU_SUP_INTEL`. Integration role is boot-time topology discovery and per-CPU validation against firmware/APIC state; risks are vendor-specific fallback behavior, fake topology on CPUID-less/Xen PV systems, and firmware/APIC mismatches only logged rather than corrected. Study note: follow the early vs non-early paths closely, because logical IDs are deferred until runtime APIC access is available.
