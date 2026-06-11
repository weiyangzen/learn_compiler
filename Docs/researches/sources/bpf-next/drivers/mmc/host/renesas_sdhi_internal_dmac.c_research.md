# Research: sources/bpf-next/drivers/mmc/host/renesas_sdhi_internal_dmac.c

Source group: `group-002320-9f774bd5f803`
Grouped report: `Docs/researches/groups/group-002320-9f774bd5f803_research.md`

## `sources/bpf-next/drivers/mmc/host/renesas_sdhi_internal_dmac.c`
- Purpose: Renesas SDHI backend using the controller’s internal DMAC instead of external SYS DMAC channels.
- Important symbols/configuration: internal DMAC register set (`DM_CM_*`), DMA cookie enum for pre-mapped vs mapped SG state, a large set of per-SoC `of_data` and `quirks`, plus `sdhi_quirks_match` for SOC-revision overrides. `global_flags` serializes broken shared RX-DMAC usage on some SoCs.
- Data/DMA path: backend implements `tmio_mmc_dma_ops`: map SG, program DMAC mode/address, start transfer from deferred work, pair DMAC-end and SD-access-end events with `end_flags`, and complete via workqueue. Pre/post request hooks support mapping reuse.
- Dependencies/integration: layered on `renesas_sdhi_probe()` with common core logic from `renesas_sdhi_core.c`, plus `tmio_mmc` DMA hook contract. Depends on SoC ID matching for late quirk overrides.
- Risks: DMA works only for single aligned SG entry on many configurations (`max_segs = 1`, 128-byte alignment requirement). RX path may be forcibly serialized globally. Multiple fallback paths disable DMA and revert to PIO. Quirk explosion means board behavior is highly data-driven.
- Study notes: understand this file as policy plus DMA glue: first resolve which `of_data`/quirks apply, then follow `renesas_sdhi_internal_dmac_start_dma()` and the paired `DMA`/`DATAEND` completion bits.
