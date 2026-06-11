# Research: sources/bpf-next/drivers/net/ethernet/allwinner/sun4i-emac.c

Source group: `group-002383-4a9fb90dce08`
Grouped report: `Docs/researches/groups/group-002383-4a9fb90dce08_research.md`

## `sources/bpf-next/drivers/net/ethernet/allwinner/sun4i-emac.c`
- Platform Ethernet driver for the Allwinner A10 EMAC: MAC/PHY setup, interrupt-driven RX/TX, optional RX DMA path, suspend/resume, and DT-based probe/remove.
- Important symbols: `struct emac_board_info`, link update helpers, MDIO attach/remove, reset/setup/powerup helpers, RX/TX paths (`emac_rx`, `emac_start_xmit`, `emac_tx_done`), optional DMA receive functions, `emac_interrupt`, and platform lifecycle methods.
- Dependencies: `sun4i-emac.h`, clocks, IRQ/OF/MDIO/PHY subsystems, Sunxi SRAM claiming, dmaengine for optional RX assist, and the netdevice core.
- Integration role: manages a relatively simple FIFO-based MAC with phylib for link state, exposing a standard netdevice on Sunxi systems described in DT.
- Risks/study notes: RX path mixes programmed I/O and optional DMA based on packet length; interrupt masking and `emacrx_completed_flag` are used as ad hoc receive serialization; TX uses only two FIFO channels and frees SKBs immediately after copy, so debugging stalls means watching FIFO bookkeeping rather than descriptor rings.
