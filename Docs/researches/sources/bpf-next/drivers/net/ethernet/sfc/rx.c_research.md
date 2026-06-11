# Research: sources/bpf-next/drivers/net/ethernet/sfc/rx.c

Source group: `group-002643-55f4e3b91be3`
Grouped report: `Docs/researches/groups/group-002643-55f4e3b91be3_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/rx.c`
- Purpose: second-half RX packet handling from validated descriptors into SKBs, including XDP, GRO, checksum state, timestamp attachment, loopback-selftest diversion, and delivery to either generic receive or channel-type-specific handlers.
- Important symbols/configuration: `efx_rx_packet()` validates lengths/fragment counts, syncs DMA, and pipelines packet completion; `__efx_rx_packet()` performs payload-touching work; `efx_do_xdp()` runs XDP actions with page-backed buffers; `efx_rx_mk_skb()` builds header+frags SKBs.
- Dependencies/integration/risk/study: depends on `rx_common.*`, XDP helpers, PTP timestamp attachment, and channel callback `receive_skb`. Risks are fragment-count assumptions, prefix-length handling, XDP incompatibility with multi-frag RX, and subtle ownership transitions of pages/skbs.
