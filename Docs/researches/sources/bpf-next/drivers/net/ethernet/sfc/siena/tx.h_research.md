# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/tx.h

Source group: `group-002648-e15d61ea3732`
Grouped report: `Docs/researches/groups/group-002648-e15d61ea3732_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/tx.h`
Contains the checksum-offload queue classifier `efx_tx_csum_type_skb()`. It maps SKB checksum state, encapsulation, and GSO flags onto `EFX_TXQ_TYPE_OUTER_CSUM` / `EFX_TXQ_TYPE_INNER_CSUM`, which determines which Siena TXQ flavor must be used. Integration-wise this is a small but central policy point between feature advertisement and queue selection. Study note: the helper assumes only advertised checksum-capable protocols reach it; unsupported combinations are expected to be filtered earlier by netdev features.
