# Research: sources/bpftool/src/struct_ops.c

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftool/src/struct_ops.c`
- Purpose: Implements `bpftool struct_ops` for enumerating, dumping, registering, and unregistering `BPF_MAP_TYPE_STRUCT_OPS` maps.
- Important symbols/configuration: `get_btf_vmlinux()`, `get_kern_struct_ops_name()`, `map_info_alloc()`, `get_next_struct_ops_map()`, `do_search()/do_one_id()`, `__do_dump()`, `do_register()`.
- Dependencies/integration: Depends heavily on kernel BTF availability and libbpf struct_ops attach APIs; uses BTF dumping to print both `bpf_map_info` and concrete struct-ops values.
- Risks and study notes: `struct bpf_map_info` is sized from kernel BTF, not compile-time headers, to stay forward-compatible; register path treats link-backed and non-link-backed struct_ops differently; global cached `btf_vmlinux` is freed only in `do_struct_ops()`.
