# Research: sources/bpf-next/arch/arm64/include/asm/arch_timer.h

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/include/asm/arch_timer.h`
- Purpose: arm64 architectural timer accessor header with erratum indirection and ECV-aware counter reads.
- Important symbols/config: `arch_timer_erratum_workaround`, `erratum_handler()`, `arch_timer_read_cntpct_el0`, `arch_timer_read_cntvct_el0`, `arch_timer_reg_write_cp15`, `__arch_counter_get_cntp/vct*`, event-stream helpers. Dependencies include alternatives, per-CPU workaround pointers, and generic clocksource interfaces. Risks/study notes: stable vs. direct reads differ when erratum handlers are installed; ECV support patches out `isb`+legacy counter reads in favor of self-synchronized system registers.
