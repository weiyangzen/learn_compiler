# Research: sources/bpf-next/kernel/bpf/prog_iter.c

Source group: `group-003904-3196913388e2`
Grouped report: `Docs/researches/groups/group-003904-3196913388e2_research.md`

## `sources/bpf-next/kernel/bpf/prog_iter.c`
- Registers the `bpf_prog` iterator target for seq_file-backed traversal over loaded programs.
- Key symbols: seq callbacks `bpf_prog_seq_*`, iterator context `struct bpf_iter__bpf_prog`, registration block `bpf_prog_reg_info`, and late init `bpf_prog_iter_init()`.
- Study note: this mirrors `map_iter.c` but is simpler: only one context arg, no attach-target filtering, no extra kfuncs.
