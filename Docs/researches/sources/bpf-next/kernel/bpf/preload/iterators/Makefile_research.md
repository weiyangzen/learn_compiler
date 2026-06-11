# Research: sources/bpf-next/kernel/bpf/preload/iterators/Makefile

Source group: `group-003904-3196913388e2`
Grouped report: `Docs/researches/groups/group-003904-3196913388e2_research.md`

## `sources/bpf-next/kernel/bpf/preload/iterators/Makefile`
- Standalone build flow for generating iterator BPF object files and libbpf skeleton headers for both endiannesses.
- Key pieces: bootstraps `bpftool`, builds static `libbpf`, compiles `iterators.bpf.c` with `--target=bpf -m<endian>`, strips debug info, then runs `bpftool gen skeleton -L`.
- Risks/study notes: output is staged under `.output`; default `all` only produces little-endian skeleton while `big` targets big-endian explicitly.
