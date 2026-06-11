# Research: sources/bpf-next/arch/arm/mach-omap2/prm44xx.c

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/prm44xx.c`
- Purpose: OMAP4-style PRM backend reused across OMAP4/5/DRA7/AM43xx. It implements PRM register access, PRCM IRQ setup, IO wakeup sequencing, reset-source translation, context-loss helpers, OMAP4 powerdomain ops, and AM43xx-specific suspend context handling.
- Important symbols: `omap4_prcm_irq_setup`, `omap44xx_prm_reset_src_map`, `omap4_vp[]`, `omap4_pwrdm_operations`, `prm_save_context()` / `prm_restore_context()`, `cpu_notifier()`, and `omap44xx_prm_init()`.
- Dependencies/integration: uses `prminst44xx` partitioned accessors, DT IRQ lookup, `soc_is_am43xx()`, `of_device_is_compatible(...,"ti,am4-prcm")`, and `enable_off_mode`.
- Risks/study notes: this file serves multiple SoC families by patching a mostly OMAP4 setup at init time. The AM43xx path uses AM43xx offsets/instances inside otherwise OMAP4-oriented logic, which is compact but easy to break. `prm_save_context()` notably reads `AM43XX_PRM_OCP_SOCKET_INST`/`AM43XX_PRM_DEVICE_INST`.
