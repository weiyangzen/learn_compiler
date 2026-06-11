# Research: sources/bpf-next/arch/arm/mach-omap2/cpuidle34xx.c

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/cpuidle34xx.c`
- Purpose: OMAP3 cpuidle driver with 7 C-states spanning MPU/core/per powerdomain combinations.
- Important symbols: `struct omap3_idle_statedata`, `omap3_idle_data[]`, `omap3_enter_idle()`, `next_valid_state()`, `omap3_enter_idle_bm()`, and two `cpuidle_driver` tables (`omap3_idle_driver`, `omap3430_idle_driver`).
- Dependencies: `powerdomain`/`clockdomain` APIs, `cpu_pm_enter/exit`, `omap_sram_idle(true)`, erratum macros, `enable_off_mode`.
- Integration role: selects the deepest legal state given CAM activity, errata, and off-mode policy; coordinates PER domain constraints with CPU idle.
- Risks: comments admit PER/CORE device-specific state handling is wrongly coupled into CPU idle selection; C1 denies MPU clockdomain idle explicitly; failure to enter CPU PM when MPU OFF falls back via `goto`.
- Study notes: latency/residency tables differ for generic OMAP3 vs measured OMAP3430/N900 data.
