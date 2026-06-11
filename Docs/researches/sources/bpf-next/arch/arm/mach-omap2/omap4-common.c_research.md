# Research: sources/bpf-next/arch/arm/mach-omap2/omap4-common.c

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap4-common.c`
- Purpose: OMAP4/5 common support for GIC/TWD/SAR/L2 cache mapping, interconnect barriers, and irqchip bootstrap.
- Important symbols: `omap_interconnect_sync()`, `omap_barrier_reserve_memblock()`, `omap_barriers_init()`, `omap4_l2c310_write_sec()`, `omap4_sar_ram_init()`, `omap_gic_of_init()`, `gic_dist_{disable,enable,disabled}()`, `gic_timer_retrigger()`.
- Dependencies: memblock, `iotable_init`, `soc_mb` hook, secure SMCs for L2 secure regs, DT irqchip discovery, TWD/GIC mappings.
- Integration role: supplies memory-ordering workaround plumbing and reusable low-level helpers consumed by SMP/PM code.
- Risks: barrier support depends on reserved DRAM page and SRAM pool allocation; OMAP4460 erratum handling reads raw GIC/TWD state and retriggers lost timer IRQs manually.
- Study notes: `soc_mb = omap4_mb` installs a platform-specific write barrier implementation.
