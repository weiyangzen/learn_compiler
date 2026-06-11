# Research: sources/bpf-next/arch/arm/mach-omap2/mcbsp.c

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/mcbsp.c`
- Purpose: tiny pdata helper for OMAP3 McBSP runtime clock-idle control.
- Important symbols: `omap3_mcbsp_force_ick_on()` and `omap3_mcbsp_init_pdata_callback()`.
- Dependencies: clock framework helpers `omap2_clk_deny_idle()/allow_idle()`.
- Integration role: injects a callback into `omap_mcbsp_platform_data` so McBSP sidetone can force interface clock active.
- Risks/study notes: comment states sidetone autoidle is broken; callback is OMAP3-specific and only initialized if pdata exists.
