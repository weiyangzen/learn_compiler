# Research: sources/bpf-next/drivers/clk/renesas/renesas-cpg-mssr.c

Source group: `group-001165-265a2ced814e`
Grouped report: `Docs/researches/groups/group-001165-265a2ced814e_research.md`

## `sources/bpf-next/drivers/clk/renesas/renesas-cpg-mssr.c`
- Purpose: main Renesas CPG/MSSR implementation for multiple SoC families, covering core clock registration, MSTP module clocks, reset-controller support, reserved-clock handling, and PM-domain integration.
- Important symbols: `cpg_mssr_priv` is the central state object; register-layout tables (`mstpsr`, `smstpcr`, `srcr`, `srstclr`, plus Gen4/RZ_T2H variants) drive family-specific MMIO behavior; `cpg_mstp_clock_endisable()` is the core gate path; `cpg_mssr_clk_src_twocell_get()` resolves DT `(CPG_CORE|CPG_MOD, id)` requests.
- Dependencies/config: common clock framework, OF clock provider API, generic PM domains, optional reset-controller support under `CONFIG_RESET_CONTROLLER`, PSCI-assisted suspend/resume save/restore under `CONFIG_PM_SLEEP && CONFIG_ARM_PSCI_FW`, SoC-specific `*_cpg_mssr_info` tables from elsewhere, and `dt-bindings/clock/renesas-cpg-mssr.h`.
- Integration role: generic backend shared by many Renesas SoC description files. It maps sparse DT module IDs into packed array indices, exposes clocks and resets to other drivers, and attaches PM clocks to consumers based on DT references.
- Risks: global singletons `cpg_mssr_priv` and `cpg_mssr_clk_domain` assume one active instance shape at a time; `cpg_mssr_attach_dev()` scans consumer `clocks` properties dynamically and only adds the first qualifying clock to PM via `goto found`; reset/status logic differs materially by `reg_layout`, so SoC data mistakes would cause silent misprogramming. `cpg_mssr_reserved_init()` depends on `/soc` reserved children and DT conventions rather than explicit assignment metadata.
- Study notes: RZ/T2H is the most special case here, with split register blocks, MRCR reset handling, mandatory dummy reads/delays, and different reset count semantics than module-clock count.
