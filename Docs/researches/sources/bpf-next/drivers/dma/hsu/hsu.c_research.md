# Research: sources/bpf-next/drivers/dma/hsu/hsu.c

Source group: `group-001263-e20ab41cca77`
Grouped report: `Docs/researches/groups/group-001263-e20ab41cca77_research.md`

## `sources/bpf-next/drivers/dma/hsu/hsu.c`
Core DMAEngine implementation for Intel High Speed UART DMA, built around `virt-dma` and scatter-gather descriptors that are loaded into a fixed four-slot hardware descriptor bank. Important symbols are `hsu_dma_chan_start()` (programs channel registers from `dma_slave_config` and SG state), exported IRQ helpers `hsu_dma_get_status()` / `hsu_dma_do_irq()`, SG prep/status/pause/resume/terminate methods, and `hsu_dma_probe()` which derives channel count from MMIO length. Integration role is to provide a reusable engine core for transport-specific wrappers like `pci.c`. Risks include errata-driven behavior embedded in code paths (`udelay(2)`, mandatory read-clear of status), residue estimation by rereading hardware descriptor TSRs, and direct freeing of the active descriptor during termination instead of routing through a more uniform completion path.
