# Research: sources/bpf-next/drivers/net/ethernet/sfc/tx.h

Source group: `group-002649-90fd07225ded`
Grouped report: `Docs/researches/groups/group-002649-90fd07225ded_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/tx.h`
- Purpose: small internal TX declarations and checksum-offload queue-type selection.
- Important symbols: `efx_tx_csum_type_skb()` maps SKB checksum/encapsulation state to `EFX_TXQ_TYPE_*` bits for queue selection.
- Dependencies: relies on SKB checksum metadata and queue-type constants defined elsewhere in the driver.
- Integration role: used by `efx_hard_start_xmit()` to choose the correct TX queue/offload capability.
- Risks: logic assumes only IPv4/IPv6 checksum cases are exposed via advertised features; unexpected SKB shapes are not deeply validated.
- Study notes: encapsulated GSO with outer UDP tunnel checksum can require both outer and inner checksum offload queues.
