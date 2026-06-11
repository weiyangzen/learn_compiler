# Research: sources/bpf-next/arch/arm/mach-omap2/prm_common.c

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/prm_common.c`
- Purpose: central PRM/PRCM glue layer. It owns global `prm_base`, PRM feature flags, PRM backend registration, generic PRCM chained interrupt handling, DT-based PRM base mapping, and clock-provider initialization.
- Important symbols: `omap_prcm_irq_handler()`, `omap_prcm_register_chain_handler()`, `prm_register()` / `prm_unregister()`, `omap2_prm_base_init()`, `omap_prcm_init()`, and the per-SoC `omap_prcm_init_data` tables matched by DT compatible strings.
- Dependencies/integration: integrates DT (`of_address_to_resource`, `of_irq_get` indirectly via backends), generic IRQ chip APIs, TI clock provider init, and all SoC-specific PRM backends.
- Risks/study notes: this is the coordination point and single-backend switchboard; double registration is rejected, but multiple DT matches are iterated and each matched node is ioremapped and optionally initialized. IRQ setup allocates descriptors dynamically and creates one generic chip per IRQSTATUS/IRQENABLE pair.
