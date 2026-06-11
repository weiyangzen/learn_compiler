# Research: sources/bpf-next/drivers/pmdomain/renesas/rcar-gen4-sysc.c

Source group: `group-003097-cdf1a955fcba`
Grouped report: `Docs/researches/groups/group-003097-cdf1a955fcba_research.md`

## `sources/bpf-next/drivers/pmdomain/renesas/rcar-gen4-sysc.c`
Purpose: shared Gen4 Renesas SYSC implementation that maps hardware power domains to generic PM domains and executes power on/off sequences through SYSC registers. Important symbols: low-level helpers `rcar_gen4_sysc_pwr_on_off()`, `rcar_gen4_sysc_power()`, `clear_irq_flags()`, domain wrapper `struct rcar_gen4_sysc_pd`, setup path `rcar_gen4_sysc_pd_setup()`, match table `rcar_gen4_sysc_matches[]`, and `postcore_initcall(rcar_gen4_sysc_pd_init)`. Dependencies/integration: MMIO via `of_iomap`, spinlock-protected register access, polling helpers, CPG/MSSR attach hooks, `simple_qos_governor`, and SoC info objects from `rcar-gen4-sysc.h`. Risks/study notes: transition logic relies on masked-but-enabled interrupts and retrying `PDRESR_ERR`; `PD_CPU`/`PD_SCU`/`PD_NO_CR` flags control whether domains are actually managed or forced always-on.
