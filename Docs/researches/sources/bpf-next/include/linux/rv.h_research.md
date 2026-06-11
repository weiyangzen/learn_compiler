# Research: sources/bpf-next/include/linux/rv.h

Source group: `group-003808-17c3880adc80`
Grouped report: `Docs/researches/groups/group-003808-17c3880adc80_research.md`

## `sources/bpf-next/include/linux/rv.h`
Purpose: runtime-verification monitor framework types for deterministic automata, optional LTL and hybrid automata monitors, and optional reactors. Important symbols: monitor-scope constants, `struct da_monitor`, `struct ltl_monitor`, `struct ha_monitor`, `union rv_task_monitor`, `struct rv_reactor`, `struct rv_monitor`, and register/unregister/react APIs.
Dependencies/integration: gated heavily by `CONFIG_RV*`, using bitmaps, timers/hrtimers, task monitor slots, debugfs dentries, and optional reactor callbacks. Risks/study notes: state representation is compact and config-dependent; `rv_ltl_valid_state()`/`rv_ltl_all_atoms_known()` are simple but rely on fixed bitmap-size assumptions.
