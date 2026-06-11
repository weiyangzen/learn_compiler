# Research: sources/binutils-gdb/sim/bfin/dv-bfin_emac.c

Source group: `group-000596-5a15d2cdf833`
Grouped report: `Docs/researches/groups/group-000596-5a15d2cdf833_research.md`

## `sources/binutils-gdb/sim/bfin/dv-bfin_emac.c`
Large EMAC model covering MMRs, MII access to child PHYs, DMA transfers, and optional host networking through `/dev/net/tun`. Important symbols are `mii_read()/mii_write()`, `bfin_emac_dma_read_buffer()` and `_write_buffer()` for RX/TX frame movement, the Linux-TUN setup path, and the `mmr_names` table matching a large register block. It integrates on several fronts: DMA master interaction, attached PHY children, external memory attachment, and optional host TAP networking; key risks are numerous `XXX` limitations (partial DMA, promiscuous/PTP/wakeup gaps), Linux/TUN host dependence, and use of process-global/static state (`dma_tx`, `flop`) that is not instance-safe.
