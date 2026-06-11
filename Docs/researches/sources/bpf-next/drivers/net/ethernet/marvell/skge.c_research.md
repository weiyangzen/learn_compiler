# Research: sources/bpf-next/drivers/net/ethernet/marvell/skge.c

Source group: `group-002544-968470bed118`
Grouped report: `Docs/researches/groups/group-002544-968470bed118_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/skge.c`
- Purpose: large PCI Ethernet driver for SysKonnect/Marvell Yukon and Genesis adapters. It implements probe/remove, DMA ring setup, RX/TX datapath, PHY handling for multiple MAC/PHY families, ethtool support, debugfs, WOL, interrupt moderation, and suspend/resume/shutdown.
- Important symbols/configuration: driver identity `DRV_NAME`/`DRV_VERSION`; ring limits (`DEFAULT_TX_RING_SIZE`, `DEFAULT_RX_RING_SIZE`, max values); hardware/port abstractions in `struct skge_hw`/`struct skge_port` (from `skge.h`); split logic for Genesis vs Yukon chips (`is_genesis()`); ethtool ops, NAPI poll (`skge_poll()`), IRQ handler (`skge_intr()`), and bring-up/tear-down (`skge_up/down()`).
- Dependencies: PCI, DMA, NAPI, ethtool, MII/PHY-like register handling done manually, debugfs, DMI quirks, PM, and many hardware register definitions from `skge.h`.
- Integration role: full standalone netdev driver supporting one- or two-port adapters. Probe resets the ASIC, creates one netdev per port, registers them, and shares a board-level interrupt/tasklet/NAPI architecture across ports.
- Risks: complexity is high and split across multiple chip families; many hardware errata workarounds are encoded as magic register sequences; some paths still use `BUG_ON`; ring/DMA lifetime correctness depends on careful ownership transitions and memory barriers; PHY access is often polled with microsecond busy-waits; interrupt masking and NAPI scheduling are tightly coupled and easy to regress.
- Study notes: the file is best read in layers: board reset/probe, per-port bring-up (`skge_up`), RX/TX ring mechanics, PHY/MAC family-specific code (Genesis XMAC/Broadcom vs Yukon/Marvell PHY), then ethtool/PM/debug features. One important architectural split is that Genesis fiber boards poll for link-up with a timer, while most other variants rely on PHY interrupts routed through a tasklet.
