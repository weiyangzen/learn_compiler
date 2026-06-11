# Research: sources/bpf-next/drivers/net/ethernet/sun/sunhme.h

Source group: `group-002662-d4a599285c78`
Grouped report: `Docs/researches/groups/group-002662-d4a599285c78_research.md`

## `sources/bpf-next/drivers/net/ethernet/sun/sunhme.h`
- Companion hardware/driver header for HME/BigMac: register offsets, bitfields, descriptor layout, ring sizing macros, PHY constants, driver state enums, and `struct happy_meal`.
- Important symbols: `GREG_*` global status/mask bits, `ETX_*`/`ERX_*` DMA engines, `BMAC_*` BigMAC core, `TCVR_*` MIF/PHY interface, DP83840-specific `CSCONFIG_*`, descriptor flags `RXFLAG_*`/`TXFLAG_*`, and feature flags `HFLAG_*`.
- Integration role: provides the compile-time ABI for `sunhme.c`. `struct happy_meal` encapsulates mapped register windows, coherent descriptor block, DMA-visible skbs, timer/autoneg state, transceiver selection, and Quattro metadata.
- Configuration details: `TX_RING_SIZE` and `RX_RING_SIZE` are fixed at 32 here; `ERX_CFG_DEFAULT(off)` bakes in checksum-start-at-14-bytes behavior; `happy_meal_alloc_skb()` enforces 64-byte RX alignment.
- Risks/study notes: ring math assumes power-of-two sizes; `happy_dev` is an untyped carrier for either `platform_device` or `pci_dev`; several flags (`HFLAG_*`) mix hardware capability and runtime state, so call sites matter more than names.
