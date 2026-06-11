# Research: sources/bpf-next/kernel/bpf/map_iter.c

Source group: `group-003904-3196913388e2`
Grouped report: `Docs/researches/groups/group-003904-3196913388e2_research.md`

## `sources/bpf-next/kernel/bpf/map_iter.c`
- Registers iterator targets for walking maps and map elements, and exposes a BTF kfunc to sum per-CPU element counters.
- Key symbols: seq callbacks `bpf_map_seq_*`, iterator registrations `bpf_map_reg_info`/`bpf_map_elem_reg_info`, attach helpers `bpf_iter_attach_map()`/`bpf_iter_detach_map()`, and kfunc `bpf_map_sum_elem_count()`.
- Risks/study notes: attach-time access-size checks use verifier-derived `max_rdonly_access`/`max_rdwr_access`; map-element iteration only supports selected map types and expands percpu value size to all CPUs; two late init paths register both iterator targets and kfunc ID set.
