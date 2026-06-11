# Research: sources/bpf-next/drivers/net/ethernet/sun/sungem.h

Source group: `group-002662-d4a599285c78`
Grouped report: `Docs/researches/groups/group-002662-d4a599285c78_research.md`

## `sources/bpf-next/drivers/net/ethernet/sun/sungem.h`
- Hardware definition header for the Sun GEM driver: global register map, TX/RX DMA blocks, MAC/MIF/PCS/WOL register bits, PHY-specific MII constants, descriptor formats, and the main `struct gem`.
- Important symbols: `GREG_*` top-level IRQ/reset/status controls, `TXDMA_*`/`RXDMA_*` ring programming, `MAC_*` config/status bits, `MIF_*` management interface framing, `PCS_*` SERDES/PCS controls, descriptor bitfields `TXDCTRL_*` and `RXDCTRL_*`.
- Descriptor/ring rules are explicit and easy to miss: descriptor tables must be 2K-aligned, RX descriptors are posted in groups of 4, RX ring cannot wrap naturally, and `NEXT_TX/NEXT_RX` assume power-of-two ring sizes.
- Integration role: ABI contract between the unseen GEM C driver and the ASIC. `struct gem` ties Linux netdev/NAPI/PCI/OF state to DMA rings, PHY handling, reset work, timers, and WOL support.
- Risks/study notes: top-level status auto-clears on `GREG_STAT` reads but not `GREG_STAT2`; reset bits must be polled to zero before any programming; TX FIFO threshold comments warn that non-max settings can trigger underruns; `RXDCTRL_FRESH(gp)` depends on runtime `rx_buf_sz` and offset math from the driver.
