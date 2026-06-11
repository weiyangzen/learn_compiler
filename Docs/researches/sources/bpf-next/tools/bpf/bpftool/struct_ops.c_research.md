# Research: sources/bpf-next/tools/bpf/bpftool/struct_ops.c

Source group: `group-004417-432078b6e5b9`
Grouped report: `Docs/researches/groups/group-004417-432078b6e5b9_research.md`

## `sources/bpf-next/tools/bpf/bpftool/struct_ops.c`
- Purpose: `bpftool struct_ops` command implementation for listing, dumping, registering, and unregistering `BPF_MAP_TYPE_STRUCT_OPS` maps.
- Important symbols: cached `btf_vmlinux`, `map_info_type_id`, `map_info_alloc()`, `get_next_struct_ops_map()`, `do_search()/do_one_id()`, `do_register()`, `do_unregister()`, `__do_dump()`.
- Dependencies/integration: depends on kernel vmlinux BTF, libbpf struct_ops attach APIs, JSON/BTF dumping, and bpffs pinning helpers. It adapts dynamically to running-kernel `struct bpf_map_info` size using BTF instead of compile-time struct size.
- Risks/study notes: strongly version-coupled to kernel BTF availability and `btf_vmlinux_value_type_id`. Registration flow distinguishes plain struct_ops maps from `BPF_F_LINK` cases; that split is key to understanding link pinning and cleanup behavior.
