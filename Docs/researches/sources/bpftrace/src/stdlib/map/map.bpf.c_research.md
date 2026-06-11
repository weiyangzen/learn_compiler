# Research: sources/bpftrace/src/stdlib/map/map.bpf.c

Source group: `group-004697-d56c186fcc51`
Grouped report: `Docs/researches/groups/group-004697-d56c186fcc51_research.md`

## `sources/bpftrace/src/stdlib/map/map.bpf.c`
Purpose: BPF stdlib helpers for map lookup, deletion, and element counting. Important symbols: wrappers `__lookup_elem`, `__delete`, `__elem_count`, weak kfunc `bpf_map_sum_elem_count`, and callback `__empty_map_elem_cb`. Dependencies: `__KERNEL__`, vendored `<linux/types.h>`, `<bpf/bpf_helpers.h>`, and kernel helpers `bpf_map_lookup_elem`, `bpf_map_delete_elem`, `bpf_for_each_map_elem`. Integration role: exposes map operations as stdlib-callable helper functions in BPF C. Risks/study notes: `__elem_count` uses kernel-version feature detection; on kernels lacking `bpf_map_sum_elem_count` it falls back to `bpf_for_each_map_elem`, whose return value semantics must match the intended count behavior.
