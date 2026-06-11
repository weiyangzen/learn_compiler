# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_fdma.c

Source group: `group-002590-92e8128f9fcf`
Grouped report: `Docs/researches/groups/group-002590-92e8128f9fcf_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_fdma.c`
- Purpose and symbols: FDMA-based RX/TX datapath with page-pool backed RX, NAPI polling, XDP integration, DMA descriptor callbacks, MTU-driven reload, and IRQ handling. Core paths are `lan966x_fdma_napi_poll`, `lan966x_fdma_xmit`, `lan966x_fdma_xmit_xdpf`, and the RX/TX alloc/start/disable/reload helpers.
- Integration, risks, study notes: this is the high-performance CPU-port path and depends on FDMA API, page_pool, XDP, PTP timestamp release hooks, and switch IFH parsing. The reload/change-MTU path is complex and worth reading carefully. Visible risk areas are descriptor/page lifecycle correctness, mixed skb/XDP/PTP TX completion handling, and error recovery during reload.
