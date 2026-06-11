# Research: sources/bpf-next/drivers/net/ethernet/sfc/rx_common.h

Source group: `group-002643-55f4e3b91be3`
Grouped report: `Docs/researches/groups/group-002643-55f4e3b91be3_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/rx_common.h`
- Purpose: declarations and small RX helpers shared across RX implementation files.
- Important symbols: `efx_rx_buf_va()`, `efx_rx_buf_hash()`, refill/recycle/discard APIs, page-split configuration, GRO entry point, RSS context lookup, filter-spec helpers, and optional RFS interfaces.
- Integration/risk/study: this header exposes the RX buffer/page model and helper contracts consumed by both generic RX code and hardware-specific RX logic. The inline accessors are small but ABI-sensitive because they assume buffer metadata layout and prefix/hash offsets are already configured correctly.
