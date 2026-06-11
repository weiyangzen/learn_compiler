# Research: sources/bpf-next/arch/arm/mach-omap2/sleep44xx.S

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/sleep44xx.S`
- Purpose: OMAP4 SMP suspend/resume assembly for CPU dormant/OFF states, including L1/L2 cache maintenance, SCU coherency transitions, secure monitor calls, and CPU wake restore entry.
- Important symbols: `omap4_finish_suspend`, `omap4_cpu_resume`, `omap_do_wfi`, SMC macros and monitor indices (`OMAP4_MON_*`), SAR RAM offsets (`OMAP44XX_SAR_RAM_BASE`).
- Dependencies/integration: depends on secure monitor services, SCU/L2 helpers, SAR RAM layout, and generic `cpu_resume`.
- Risks/study notes: only built for `CONFIG_SMP && CONFIG_PM`; logic diverges for HS vs GP devices. It carefully handles coherent-to-noncoherent transitions, which are notoriously failure-prone if ordering or monitor calls are wrong.
