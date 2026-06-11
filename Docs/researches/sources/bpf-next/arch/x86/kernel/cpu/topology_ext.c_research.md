# Research: sources/bpf-next/arch/x86/kernel/cpu/topology_ext.c

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/topology_ext.c`
Implements parsing of extended CPUID topology leaves `0x1f`, `0x0b`, and AMD `0x80000026`. Important pieces are `enum topo_types`, the domain maps `topo_domain_map_0b_1f`/`topo_domain_map_80000026`, the per-subleaf decoder `topo_subleaf()`, and the public selector `cpu_parse_topology_ext()`. Dependencies are CPUID subleaf access, `topology_set_dom()/topology_update_dom()`, CPU capability setting (`X86_FEATURE_XTOPOLOGY`), and printk-based firmware diagnostics. Its integration role is the preferred structured topology path before legacy parsing; risks are unknown future domain types, broken firmware reporting shift 0 with multiple SMT threads, and semantics differences between Intel and AMD leaf encodings. Study note: the `last_dom` fallback logic is a compatibility escape hatch, not a principled mapping.
