# Research: sources/bpf-next/kernel/bpf/map_in_map.h

Source group: `group-003904-3196913388e2`
Grouped report: `Docs/researches/groups/group-003904-3196913388e2_research.md`

## `sources/bpf-next/kernel/bpf/map_in_map.h`
- Small public internal header exposing map-in-map helpers.
- Important surface: alloc/free for inner-map metadata, FD resolution helpers, and `bpf_map_fd_sys_lookup_elem()` ID projection.
- Study note: this file is the narrow contract consumed by map implementations that store map references.
