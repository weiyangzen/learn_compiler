# Research: sources/bpf-next/include/soc/fsl/qe/ucc.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/fsl/qe/ucc.h`
Small common UCC control header. It defines `enum ucc_speed_type`, prototypes for setting UCC type, muxing clocks/sync, and toggling grant/TSA/breakpoint bits, plus tiny inline wrappers for individual mux features.

Integration role is a shared control layer used by both UCC fast and slow users. Risks are mostly routing correctness: wrong QE mux programming can miswire clocks/syncs across ports. Study note: this file is intentionally thin; most substantive configuration lives in `ucc_fast.h` and `ucc_slow.h`.
