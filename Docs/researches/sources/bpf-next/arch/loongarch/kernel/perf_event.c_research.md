# Research: sources/bpf-next/arch/loongarch/kernel/perf_event.c

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/perf_event.c`
Purpose: PMU backend for generic perf events, raw events, cache events, callchains, and overflow IRQ handling. Important symbols are `perf_callchain_user`, `perf_callchain_kernel`, `struct loongarch_pmu`, `loongarch_pmu_*` counter/control helpers, `pmu_handle_irq`, `__hw_perf_event_init`, and `init_hw_perf_events`. Dependencies include CSR perf counters, interrupt line `INT_PCOV`, unwind/callchain helpers, perf core APIs, and cpucfg PMU capability fields. Integration role: maps perf event types to Loongson PMU event IDs, allocates local counters, manages period reload, and services overflows. Risks/study notes: implementation currently hardcodes only four CSR counter accessors while `num_counters` is read from hardware; if hardware reports more counters, higher indices would WARN and malfunction.
