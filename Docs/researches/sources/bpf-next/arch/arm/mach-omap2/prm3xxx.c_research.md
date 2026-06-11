# Research: sources/bpf-next/arch/arm/mach-omap2/prm3xxx.c

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/prm3xxx.c`
- Purpose: OMAP3 PRM backend with much broader PM integration: PRCM chained IRQ setup, VP IRQ handling, DPLL reset reboot, IO-chain wakeup management, modem/IVA handling, powerdomain ops, and late DT IRQ hookup.
- Important symbols: `omap3_prcm_irq_setup`, `omap3xxx_prm_reset_src_map`, VP helpers (`omap3_prm_vp_check_txdone`), `omap3_prm_init_pm()`, `omap3_prm_reconfigure_io_chain()`, and `omap3_pwrdm_operations`.
- Dependencies/integration: depends on CM helpers, DT IRQ lookup, SoC feature detection (`omap3_has_io_wakeup`, `omap3_has_io_chain_ctrl`), and common PRM IRQ registration from `prm_common.c`.
- Risks/study notes: many branches depend on silicon revision/features; wakeup and IO-chain code is ES-sensitive. `omap3xxx_prm_clear_mod_irqs()` temporarily enables clocks to clear wakeups, so wrong module/reg selection would affect live hardware behavior.
