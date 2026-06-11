# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_rss.h

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_rss.h`
Purpose: fixed-size RSS key and CPU indirection-table host-side layouts.
Important symbols/configuration: `ENIC_RSS_LEN` is 40 bytes via 4 keys × 10 bytes each; unions expose both byte-structured and raw `u64[]` views for DMA transport.
Dependencies/integration: used with `enic_set_rss_key()` and `enic_set_rss_cpu()` devcmds.
Risks: layout assumes firmware expects padded 64-bit chunks, not tightly packed 40/128 bytes.
Study notes: this is transport/storage schema only; no hashing policy logic is present.
