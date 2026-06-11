# Research: sources/bpf-next/include/linux/pm-trace.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/pm-trace.h`
Purpose: PM trace support interface. Key symbols: `pm_trace_enabled`, `pm_trace_rtc_abused`, helpers `pm_trace_rtc_valid()`, `pm_trace_is_enabled()`, trace-generation prototypes, and `TRACE_DEVICE` macro with config-dependent stubs. Integration role is optional suspend/resume tracing using RTC-backed fingerprints. Risks/study: under `!CONFIG_PM_TRACE`, macros collapse to no-ops, so callers must not rely on side effects.
