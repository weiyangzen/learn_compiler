# Research: sources/bpf-next/drivers/hsi/controllers/omap_ssi.h

Source group: `group-001874-86109fd5334e`
Grouped report: `Docs/researches/groups/group-001874-86109fd5334e_research.md`

## `sources/bpf-next/drivers/hsi/controllers/omap_ssi.h`
- Purpose: shared internal interface for OMAP SSI controller and port implementation.
- Important symbols: `struct omap_ssm_ctx` stores shadow TX/RX hardware configuration; `struct omap_ssi_port` owns per-port queues, wake-line state, PM-shadowed register state, and mapped SST/SSR regions; `struct omap_ssi_controller` owns SYS/GDD mappings, DMA tasklet state, clock notifier, and port array.
- Dependencies: tied to Linux HSI core types, platform devices, GPIO descriptors, interrupts, and MMIO. `omap_ssi_port_update_fclk()` and `ssi_port_pdriver` are cross-file linkage points.
- Integration role: this header is the internal ABI between `omap_ssi_core.c` and `omap_ssi_port.c`.
- Risks/study notes: many fields are shadow copies for runtime-PM restore and clock-rate changes, so stale shadow state would directly corrupt hardware reprogramming after suspend/resume or DVFS transitions.
