# Research: sources/bpf-next/kernel/bpf/mprog.c

Source group: `group-003904-3196913388e2`
Grouped report: `Docs/researches/groups/group-003904-3196913388e2_research.md`

## `sources/bpf-next/kernel/bpf/mprog.c`
- Multi-program attachment array manipulation: resolves “relative” attach/detach positions, and performs replace/insert/delete against `bpf_mprog_entry`.
- Key symbols: tuple resolvers `bpf_mprog_link()/prog()/tuple_relative()`, position calculators `bpf_mprog_pos_exact/before/after`, mutators `bpf_mprog_replace/insert/delete`, and user-facing flows `bpf_mprog_attach()`, `bpf_mprog_detach()`, `bpf_mprog_query()`.
- Risks/study notes: flag combinations (`BPF_F_LINK`, `BPF_F_ID`, `BPF_F_BEFORE`, `BPF_F_AFTER`, `BPF_F_REPLACE`) are heavily validated and must converge on one index; query copies revision/count/IDs back to userspace and returns `-ENOSPC` if caller buffer is short; semantics around link-backed entries are stricter on detach.
