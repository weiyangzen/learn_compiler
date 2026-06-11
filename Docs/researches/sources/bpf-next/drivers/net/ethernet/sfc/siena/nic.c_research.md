# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/nic.c

Source group: `group-002647-2daa79931935`
Grouped report: `Docs/researches/groups/group-002647-2daa79931935_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/nic.c`
- Purpose: shared low-level NIC utilities: coherent buffer allocation, interrupt hookup/teardown, register dump enumeration, and generic stats description/update helpers.
- Important symbols: `efx_siena_alloc_buffer()/free_buffer()`, `efx_siena_init_interrupt()/fini_interrupt()`, `efx_siena_get_regs_len()/get_regs()`, `efx_siena_describe_stats()`, `efx_siena_update_stats()`, `efx_siena_fix_nodesc_drop_stat()`.
- Dependencies: PCI DMA APIs, IRQ APIs, revision-specific register offsets/tables from `farch_regs.h`, and driver state in `net_driver.h`.
- Integration role: reusable infrastructure called by port stats, PTP sync buffers, register-dump ethtool paths, and startup/shutdown sequencing.
- Risks: register dump logic depends on revision-gated metadata tables and only supports steps `4/8/16/32`; stats conversion only supports DMA widths `16/32/64`; `fix_nodesc_drop_stat()` preserves monotonic user-visible drop counts by tracking “while down” deltas in driver state.
- Study notes: `efx_nic_regs`/`efx_nic_reg_tables` are effectively the hardware-visible dump manifest for supported Falcon/Siena/EF10 revisions in this subset.
