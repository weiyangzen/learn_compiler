# Research: sources/bpf-next/arch/arm/mach-imx/gpc.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-imx/gpc.c`
- Purpose: i.MX6 GPC interrupt-controller/power-controller glue, especially wake IRQ masking and low-power ARM/L2 control.
- Important symbols: `imx_gpc_set_arm_power_*`, `imx_gpc_pre_suspend()/post_resume()`, `imx_gpc_mask_all()/restore_all()`, `imx_gpc_irq_set_wake()`, hierarchical domain init `IRQCHIP_DECLARE(imx_gpc, ...)`, `imx_gpc_check_dt()`.
- Dependencies/integration/risk: sits between child IRQ users and parent GIC; wake-mask arrays and IMR save/restore are central to suspend correctness, and outdated DT handling intentionally degrades functionality.
