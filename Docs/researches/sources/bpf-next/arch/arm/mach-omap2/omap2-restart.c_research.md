# Research: sources/bpf-next/arch/arm/mach-omap2/omap2-restart.c

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap2-restart.c`
- Purpose: OMAP2 restart path requiring DPLL bypass/reprogramming before system reset.
- Important symbols: `omap2xxx_restart()`, `reset_virt_prcm_set_ck`, `reset_sys_ck`, `omap2xxx_common_look_up_clks_for_reset()`.
- Dependencies: clock framework and `omap_prm_reset_system()`.
- Integration role: machine restart hook plus early clock lookup via `omap_postcore_initcall`.
- Risks/study notes: no error handling inside `omap2xxx_restart()` for `clk_set_rate()`; reboot command string is intentionally ignored.
