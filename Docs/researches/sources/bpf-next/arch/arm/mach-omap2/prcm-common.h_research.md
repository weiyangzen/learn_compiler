# Research: sources/bpf-next/arch/arm/mach-omap2/prcm-common.h

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/prcm-common.h`
- Purpose: shared OMAP2/3/4+ PRCM/PRM/CM constants and core types. It centralizes module offsets (`OCP_MOD`, `MPU_MOD`, `CORE_MOD`, etc.), per-SoC instance offsets, shared enable/status bit definitions, timeout helpers, and common init/IRQ metadata structs.
- Important symbols: `omap_test_timeout()` is the common busy-wait primitive used by reset and wakeup paths; `struct omap_prcm_irq_setup` describes chained PRCM IRQ handling; `struct omap_prcm_init_data` carries per-block init metadata from DT/iomap setup into SoC-specific init code.
- Dependencies/integration: included broadly by PRM/CM/PRCM code; relies on `udelay()` and Linux types when not assembling. The exported APIs (`omap_prcm_register_chain_handler`, `omap_prcm_event_to_irq`, suspend hooks) are implemented in `prm_common.c`.
- Risks/study notes: this header mixes generations heavily, including negative module offsets (`OMAP3430_IVA2_MOD`) and repeated bit naming patterns across families; misuse of the wrong SoC mask/offset is easy and would silently hit wrong registers.
