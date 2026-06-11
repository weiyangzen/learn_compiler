# Research: sources/bpf-next/drivers/ata/pata_mpc52xx.c

Source group: `group-001047-30b1b86f58f1`
Grouped report: `Docs/researches/groups/group-001047-30b1b86f58f1_research.md`

## `sources/bpf-next/drivers/ata/pata_mpc52xx.c`
Freescale MPC52xx on-chip ATA driver using platform resources, custom timing computation, and BestComm DMA instead of PCI BMDMA.

- Important symbols: `struct mpc52xx_ata_priv` stores IPB bus period, MMIO register block, per-device computed timings, selected device cache, and BestComm DMA state; `struct mpc52xx_ata` models the full host/FIFO/taskfile register map.
- Timing/config: `mpc52xx_ata_compute_pio_timings()`, `_compute_mdma_timings()`, and `_compute_udma_timings()` translate ATA specs into controller register fields using either 66 MHz or 132 MHz timing tables selected from IPB frequency; `mpc52xx_ata_apply_timings()` pushes per-device register sets.
- DMA path: `mpc52xx_ata_build_dmatable()` emits BestComm buffer descriptors from the scatterlist, splitting segments at `MAX_DMA_BUFFER_SIZE`; `bmdma_setup/start/stop/status` actually drive controller DMA mode bits and the external BestComm task.
- Integration role: OF probe reads optional `mwdma-mode` and `udma-mode` properties to advertise only board-supported DMA modes, initializes hardware with `mpc52xx_ata_hw_init()`, then exposes a standard libata host.
- Risks/study notes: board DT is authoritative for DMA enablement because routing and silicon errata vary; `mpc52xx_ata_compute_udma_timings()` only accepts speeds 0..2 despite timing tables having more entries, so exposed UDMA is intentionally limited.
