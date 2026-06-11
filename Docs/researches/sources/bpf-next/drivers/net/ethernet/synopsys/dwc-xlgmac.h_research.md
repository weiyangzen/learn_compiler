# Research: sources/bpf-next/drivers/net/ethernet/synopsys/dwc-xlgmac.h

Source group: `group-002664-3750faa6247f`
Grouped report: `Docs/researches/groups/group-002664-3750faa6247f_research.md`

## `sources/bpf-next/drivers/net/ethernet/synopsys/dwc-xlgmac.h`
- Purpose: private/public core header for the Synopsys XLGMAC driver; it defines ring/descriptor formats, driver-wide limits, hardware feature discovery structures, and the operation tables that other XLGMAC source files plug into.
- Important symbols: descriptor sizing (`XLGMAC_TX_DESC_CNT`, `XLGMAC_RX_DESC_CNT`, `XLGMAC_TX_MAX_DESC_NR`), register bit helpers (`XLGMAC_GET_REG_BITS*`, `XLGMAC_SET_REG_BITS*`), ring accessor `XLGMAC_GET_DESC_DATA`, and the main state objects `xlgmac_ring`, `xlgmac_channel`, `xlgmac_pdata`, `xlgmac_hw_ops`, `xlgmac_desc_ops`, `xlgmac_hw_features`.
- Dependencies/integration: pulls in DMA, netdev, workqueue, PHY, VLAN, bitops, and timecounter kernel APIs; function declarations at the end show this header is the common contract for probe/remove, netdev/ethtool ops, feature discovery, descriptor dumps, and hardware/descriptor backend initialization.
- Risks: heavy use of statement-expression macros and manual bitfield masking makes call-site type/endianness mistakes easy; `XLGMAC_GET_DESC_DATA` assumes descriptor counts are power-of-two ring sizes; several structs mix hot-path packet state, DMA bookkeeping, and saved partial-RX state, so lifecycle bugs would be hard to debug.
- Study notes: read this header as the driver map first, especially the split between policy/state in `xlgmac_pdata` and hardware-specific behavior in `hw_ops`/`desc_ops`; RSS support, per-channel IRQ layout, and feature flags are all surfaced here.
