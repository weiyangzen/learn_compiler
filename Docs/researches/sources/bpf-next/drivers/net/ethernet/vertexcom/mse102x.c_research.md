# Research: sources/bpf-next/drivers/net/ethernet/vertexcom/mse102x.c

Source group: `group-002672-f05646bebfab`
Grouped report: `Docs/researches/groups/group-002672-f05646bebfab_research.md`

## `sources/bpf-next/drivers/net/ethernet/vertexcom/mse102x.c`
- Purpose: SPI Ethernet driver for Vertexcom MSE1021/MSE1022 chips, implementing a framed SPI transport with a command/response handshake around Ethernet packets.
- Important symbols/configuration: protocol markers `DET_CMD`, `DET_SOF`, `DET_DFT`; command encoding via `CMD_RTS`/`CMD_CTR`, `CMD_MASK`, `LEN_MASK`; SPI speed bounds `MIN_FREQ_HZ`/`MAX_FREQ_HZ`; software queue cap `TX_QUEUE_MAX`.
- Core structures: `mse102x_net` holds netdev-facing state, TX skb queue, and custom stats; `mse102x_net_spi` adds SPI transport state, a mutex for serialized frame exchange, workqueue TX path, and optional debugfs state.
- Runtime flow: TX is asynchronous through `tx_work`, which repeatedly negotiates `CMD_RTS`/`CMD_CTR` before sending a frame wrapped with SOF/footer; RX runs in the threaded IRQ, polls a command response for frame length, then reads an SOF+payload+footer SPI frame and injects it with `netif_rx`.
- Dependencies/integration: uses SPI core, OF MAC-address helpers (`of_get_ethdev_address`), ethtool stats, debugfs, threaded IRQs, and standard netdev ops. Device matching is both DT (`vertexcom,mse1021`/`mse1022`) and SPI-ID based.
- Risks: TX and RX both serialize on one mutex and one reusable `spi_transfer`, so throughput is intentionally single-lane; RX assumes one interrupt per incoming packet; invalid command/length responses still require consuming a maximal-sized frame, which is protocol-correct but expensive. Driver stats are private and separate from `ndev->stats`, so debugging needs both views.
- Study notes: no PHY management or link negotiation is visible; `netif_carrier_on()` is forced at open time, so link semantics appear transport-driven rather than PHY-driven.
