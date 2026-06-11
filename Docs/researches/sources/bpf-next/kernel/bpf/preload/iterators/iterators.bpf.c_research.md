# Research: sources/bpf-next/kernel/bpf/preload/iterators/iterators.bpf.c

Source group: `group-003904-3196913388e2`
Grouped report: `Docs/researches/groups/group-003904-3196913388e2_research.md`

## `sources/bpf-next/kernel/bpf/preload/iterators/iterators.bpf.c`
- Embedded BPF iterator program source that prints human-readable map and program summaries for preload/debug use.
- Key symbols: CO-RE-preserved struct definitions for `bpf_map`, `bpf_prog`, `bpf_prog_aux`, helper `get_name()`, ksym `bpf_map_sum_elem_count()`, and iterator entrypoints `dump_bpf_map` / `dump_bpf_prog`.
- Risks/study notes: relies on partial kernel struct shape knowledge plus BTF/CO-RE field access; `dump_bpf_prog` dereferences `aux->func_info[0]`, `attach_func_name`, and `dst_prog->aux->name`, so output assumes these fields are present and meaningful for iterated programs.
