# Research: sources/bpf-next/arch/xtensa/kernel/perf_event.c

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/kernel/perf_event.c`
Purpose: PMU driver for Xtensa perf counters. Key symbols: PMU ERI register addresses, event tables, cache-event mapping, per-CPU counter slots, overflow IRQ handler, `xtensa_pmu` methods. Dependencies: external register access (`get_er`/`set_er`), profiling IRQ, stacktrace callchains. Integration role: integrates Xtensa PMU with generic perf. Risks/study notes: raw config filtering is minimal but rejects “previous counter” select; overflow accounting and period reload logic are central to sampling correctness.
