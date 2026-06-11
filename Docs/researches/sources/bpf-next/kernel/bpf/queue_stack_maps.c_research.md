# Research: sources/bpf-next/kernel/bpf/queue_stack_maps.c

Source group: `group-003904-3196913388e2`
Grouped report: `Docs/researches/groups/group-003904-3196913388e2_research.md`

## `sources/bpf-next/kernel/bpf/queue_stack_maps.c`
- Implements queue and stack BPF maps as fixed-size circular storage with push/pop/peek operations and no key-based lookup/update semantics.
- Key symbols: `struct bpf_queue_stack`, helpers for empty/full checks, `queue_map_*` vs `stack_map_*` accessors, shared `queue_stack_map_push_elem()`, and `queue_map_ops` / `stack_map_ops`.
- Risks/study notes: `BPF_EXIST` is repurposed as “overwrite oldest when full”; all operations serialize on one `rqspinlock_t`; `lookup_elem`, `update_elem`, `delete_elem`, and `get_next_key` intentionally return unsupported/invalid results.
