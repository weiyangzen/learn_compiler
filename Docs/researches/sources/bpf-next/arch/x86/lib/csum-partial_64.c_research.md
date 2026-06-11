# Research: sources/bpf-next/arch/x86/lib/csum-partial_64.c

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/csum-partial_64.c`
64-bit C implementation of `csum_partial` and `ip_compute_csum`, tuned for small aligned regions such as IPv6 headers. Important helpers are `csum_finalize_sum()` and `update_csum_40b()`, with the main routine processing 80-byte dual-lane chunks, then 40/32/16/8-byte blocks and a zeropadded tail via `load_unaligned_zeropad()`. Dependencies are inline asm adds-with-carry and `asm/checksum.h`. Study note: the comment about the 40-byte hot path explains the unusual chunk sizing.
