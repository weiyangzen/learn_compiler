# Research: sources/bpf-next/include/net/netns/nftables.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netns/nftables.h`
A tiny per-netns nftables state holder with `base_seq` and `gencursor`. It integrates directly with the generation-mask helpers in `nf_tables.h`, so even this small struct is on the correctness path for rule activation/deactivation.
