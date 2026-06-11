# Research: sources/bpf-next/kernel/trace/rv/monitors/wwnr/Kconfig

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/wwnr/Kconfig`
Purpose/integration: enables `wwnr`, a sample per-task “wakeup while not running” monitor.  
Symbols/config/deps: depends on `RV`; selects `DA_MON_EVENTS_ID`.  
Risks/study notes: help text says the model is intentionally broken to test reactors, so violations are expected and pedagogical.
