# Research: sources/bpf-next/tools/bpf/bpftool/skeleton/pid_iter.h

Source group: `group-004417-432078b6e5b9`
Grouped report: `Docs/researches/groups/group-004417-432078b6e5b9_research.md`

## `sources/bpf-next/tools/bpf/bpftool/skeleton/pid_iter.h`
- Purpose: shared ABI for iterator output records.
- Important symbols: `struct pid_iter_entry` with `id`, `pid`, `bpf_cookie`, `has_bpf_cookie`, `comm[16]`.
- Dependencies/integration: consumed by the BPF iterator program and corresponding userspace reader in bpftool; field order/layout matters.
- Risks/study notes: small header, but ABI-sensitive. Any change must stay synchronized with readers and with the comment in `pid_iter.bpf.c` referencing `main.h` enum alignment.
