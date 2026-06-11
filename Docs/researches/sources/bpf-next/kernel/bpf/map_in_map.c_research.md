# Research: sources/bpf-next/kernel/bpf/map_in_map.c

Source group: `group-003904-3196913388e2`
Grouped report: `Docs/researches/groups/group-003904-3196913388e2_research.md`

## `sources/bpf-next/kernel/bpf/map_in_map.c`
- Manages inner-map metadata and FD-to-inner-map resolution for map-in-map types, including compatibility checks and lifecycle handling.
- Key symbols: `bpf_map_meta_alloc()`, `bpf_map_meta_free()`, `bpf_map_meta_equal()`, `bpf_map_fd_get_ptr()`, `bpf_map_fd_put_ptr()`. It duplicates BTF record metadata and, for array/percpu-array inners, copies extra layout fields needed by verifier/equality logic.
- Risks/study notes: explicitly rejects nested map-in-map (`inner_map->inner_map_meta`); equality depends on map type/shape/BTF record compatibility, not pointer identity; deferred put path toggles `free_after_rcu_gp` vs `free_after_mult_rcu_gp` based on outer-map sleepable usage.
