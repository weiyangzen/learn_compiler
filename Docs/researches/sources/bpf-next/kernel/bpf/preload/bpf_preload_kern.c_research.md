# Research: sources/bpf-next/kernel/bpf/preload/bpf_preload_kern.c

Source group: `group-003904-3196913388e2`
Grouped report: `Docs/researches/groups/group-003904-3196913388e2_research.md`

## `sources/bpf-next/kernel/bpf/preload/bpf_preload_kern.c`
- Module that loads embedded iterator BPF programs, attaches them, converts returned FDs to owned `bpf_link *`, and exposes them through `bpf_preload_ops`.
- Key symbols: global `maps_link`, `progs_link`, `skel`; `load_skel()`, `free_links_and_skel()`, module init/exit, and endian-selected skeleton include.
- Risks/study notes: closes skeleton-owned FDs after converting them to link refs to avoid inheriting stdio FDs in init context; failure cleanup is centralized; integration depends entirely on generated skeleton layout (`skel->links.dump_bpf_*_fd`).
