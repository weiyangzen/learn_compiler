# Research: sources/bpf-next/drivers/net/ethernet/altera/altera_tse.h

Source group: `group-002384-a3ecf44b51a7`
Grouped report: `Docs/researches/groups/group-002384-a3ecf44b51a7_research.md`

## `sources/bpf-next/drivers/net/ethernet/altera/altera_tse.h`
- Purpose: central hardware/driver contract for the Altera Triple-Speed Ethernet (TSE) MAC: register layout, bit definitions, DMA abstraction, per-device private state, and MMIO helpers.
- Important symbols: `struct altera_tse_mac` and `struct altera_tse_mdio` mirror the device register map; `MAC_CMDCFG_*` encodes `command_config`; `struct altera_dmaops` abstracts SGDMA vs MSGDMA; `struct altera_tse_private` is the runtime state carried by `netdev_priv()`.
- Dependencies: Linux net stack (`netdevice.h`, `skbuff` via `struct sk_buff`), PHY/phylink (`phy.h`, `phylink.h`), DMA APIs, list/spinlock primitives, MMIO accessors.
- Integration role: all other TSE sources consume this header for register offsets via `tse_csroffs()`, ring buffer bookkeeping, and DMA backend callbacks.
- Risks: register structs are ABI-like MMIO overlays, so field order/size is critical; the simple `csrrd*/csrwr*` helpers do raw offset arithmetic without additional validation; optional register blocks are documented but still part of the struct, so readers must know which IP configuration is actually present.
- Study notes: trace `command_config`, `tx_cmd_stat`, `rx_cmd_stat`, and the `dmaops` vtable first; those are the main seams between MAC control, DMA engines, and phylink.
