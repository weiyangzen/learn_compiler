# Research: sources/bpf-next/arch/arm/mach-omap2/display.c

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/display.c`
- Purpose: OMAP2+ display integration layer: DSS version detection, helper-device registration, DSI pad mux control, and safe DSS reset sequencing.
- Important symbols: `omap_display_get_version()`, `omapdss_init_fbdev()`, `omapdss_init_of()`, `omap4_dsi_mux_pads()`, `dispc_disable_outputs()`, `omap_dss_reset()`.
- Dependencies: `syscon/regmap` for OMAP4 DSI pad mux, DT DSS node discovery, `omap_hwmod` register access, `omap_init_{vrfb,fb,vout}()`, SoC/revision helpers.
- Integration role: bridges board/DT DSS presence into helper platform devices and implements reset-time output quiescing before hwmod reset.
- Risks: helper-device registration is multi-step with partial-failure paths; `omap4_dsi_mux_syscon` is optional and read/write errors propagate only from pad helper; `dispc_disable_outputs()` waits for framedone interrupts with fixed timeout.
- Study notes: reset path depends on `dev_attr` from `dss_dispc` hwmod to know manager count and TV framedone behavior.
