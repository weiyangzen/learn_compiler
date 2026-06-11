# Research: sources/bpf-next/samples/seccomp/bpf-helper.c

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/seccomp/bpf-helper.c`
- Purpose / key symbols: support library for the macro-based seccomp sample, implementing `bpf_resolve_jumps`, label interning via `seccomp_bpf_label`, and filter pretty-printing via `seccomp_bpf_print`.
- Dependencies / integration / risks / study notes: integrates with `bpf-fancy.c` by turning placeholder JA instructions into resolved forward jumps; the backward scan in `bpf_resolve_jumps` encodes the “no backward jumps in BPF” assumption, which is the key study point.
