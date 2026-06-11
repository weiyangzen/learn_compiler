# Research: sources/bpf-next/drivers/bcma/host_soc.c

Source group: `group-001059-fbe6b016ecc4`
Grouped report: `Docs/researches/groups/group-001059-fbe6b016ecc4_research.md`

## `sources/bpf-next/drivers/bcma/host_soc.c`
Purpose: BCMA host adapter for SoC-integrated BCMA buses.

Important symbols/configuration: `bcma_host_soc_ops` is a direct MMIO accessor table using `readb/readw/readl` and wrapper-space `aread32/awrite32`; early SoC init is split between `bcma_host_soc_register` and `bcma_host_soc_init`; OF platform support is in `bcma_host_soc_probe/remove` and `bcma_host_soc_of_match`.

Dependencies/integration: depends on direct per-core `io_addr`/`io_wrap` mappings created by scanning, `bcma_bus_early_register`/`bcma_bus_register`, and device tree helpers like `of_iomap`.

Risks: block I/O helpers use raw accessors and manual loops, so alignment/count assumptions matter; wrapper access warns and returns dummy values if wrapper mapping is absent; there are two SoC entry paths (plain `bcma_soc` and OF platform) that must stay behaviorally aligned.

Study notes: unlike PCI host mode, SoC access does not retarget a shared window; each discovered core gets its own mapped base in `scan.c`.
