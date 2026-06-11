# Research: sources/bpf-next/drivers/net/ethernet/marvell/mvpp2/mvpp2.h

Source group: `group-002528-a6e8a8719d90`
Grouped report: `Docs/researches/groups/group-002528-a6e8a8719d90_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/mvpp2/mvpp2.h`
- Purpose: master hardware/driver header for PPv2. It contains register definitions, sizing constants, descriptor layouts, driver-wide structs, and cross-file function prototypes.
- Important symbols: `struct mvpp2` is the shared device context; `struct mvpp2_port` is the per-netdev state; `struct mvpp2_rx_queue`, `struct mvpp2_tx_queue`, and `struct mvpp2_bm_pool` model DMA rings and BM pools; `struct mvpp21_*`/`mvpp22_*` descriptor structs capture the hardware ABI for PPv2.1 vs PPv2.2/2.3.
- Configuration/hardware split: macros distinguish PPv2 generations (`MVPP21`, `MVPP22`, `MVPP23`), register regions (parser, classifier, BM, TX scheduler, GMAC/XLG/XPCS/PTP), and optional PTP hooks under `CONFIG_MVPP2_PTP`.
- Dependencies: core networking (`net_device`, phylink, XDP, flow offload, page_pool), clocks/regmap, DMA, ethtool-facing classifier/RSS support, and optional timestamping support.
- Integration role: this is the central contract between `mvpp2_main.c`, parser/classifier code, debugfs, and optional PTP code. It also defines many hardware-facing constants that user-visible behavior depends on, such as RX headroom, queue limits, BM pool sizes, and coalescing defaults.
- Risks: header is dense and multi-generational, so a wrong register/mask selection by `hw_version` can silently program the wrong block. The descriptor structs are hardware ABI-critical; any padding/layout mismatch would be fatal.
- Study notes: separate it mentally into domains: datapath descriptors, queue/buffer sizing, BM, parser/classifier, MAC/PCS/PTP, and driver state. The RX/TX descriptor unions are especially important for understanding generation-specific code paths.
