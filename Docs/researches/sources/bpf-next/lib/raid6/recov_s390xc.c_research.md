# Research: sources/bpf-next/lib/raid6/recov_s390xc.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid6/recov_s390xc.c`
- s390 recovery backend combining bulk `xc` block XOR with scalar GF table application over 256-byte blocks.
- `xor_block()` is the key primitive, and both recovery routines follow the generic delta-syndrome method from `recov.c`. Study note: this backend is hybrid rather than fully vectorized, using the architecture’s strong memory-XOR instruction for the bulk linear step.
