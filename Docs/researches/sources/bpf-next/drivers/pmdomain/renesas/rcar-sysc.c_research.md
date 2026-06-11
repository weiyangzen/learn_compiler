# Research: sources/bpf-next/drivers/pmdomain/renesas/rcar-sysc.c

Source group: `group-003097-cdf1a955fcba`
Grouped report: `Docs/researches/groups/group-003097-cdf1a955fcba_research.md`

## `sources/bpf-next/drivers/pmdomain/renesas/rcar-sysc.c`
Purpose: shared Renesas R-Car Gen2/Gen3 SYSC backend implementing power transitions, domain registration, subdomain hierarchy, optional extmask handling, and R8A7779 CPU helpers. Important symbols: register definitions, `struct rcar_sysc_pd`, `rcar_sysc_power()`, `rcar_sysc_pd_setup()`, DT match table `rcar_sysc_matches[]`, two-stage init (`early_initcall` for domain build and `postcore_initcall` for provider registration), and `rcar_sysc_power_{down,up}_cpu()` under `CONFIG_ARCH_R8A7779`. Dependencies/integration: `of_iomap`, poll helpers, spinlock, CPG MSTP/MSSR clock-domain attach, SoC info from `rcar-sysc.h`, and optional `SYSCEXTMASK` usage. Risks/study notes: pay attention to split initialization timing, mutable global `rcar_sysc_onecell_np`, and flag-driven behavior (`PD_OFF_DELAY`, `PD_CPU_NOCR`, extmask quirks).
