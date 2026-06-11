# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_meta_access.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_meta_access.c`
XDP metadata window access tests around `xdp_md->data_meta`, `data`, and `data_end`. Important symbols are the twelve small naked programs that vary pointer arithmetic order, bounds checks, helper invalidation (`bpf_xdp_adjust_meta`), and atomic-derived offsets to prove when meta-region reads are valid. Integration role is verifier packet/meta-pointer relation coverage; risk is unsound bounds reasoning when metadata and packet data ranges are mixed.
