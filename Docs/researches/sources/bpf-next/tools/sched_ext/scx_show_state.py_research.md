# Research: sources/bpf-next/tools/sched_ext/scx_show_state.py

Source group: `group-004569-eebda0898614`
Grouped report: `Docs/researches/groups/group-004569-eebda0898614_research.md`

## `sources/bpf-next/tools/sched_ext/scx_show_state.py`
- Purpose: drgn script that introspects live kernel sched_ext state.
- Important symbols: `read_int`, `read_atomic`, `read_static_key`, `state_str`, direct reads from `prog[...]` names like `scx_root`, `scx_enable_state_var`, `__scx_enabled`.
- Dependencies: `drgn`, a live `prog` object from the drgn runtime, kernel symbol names exported in the target image.
- Integration role: read-only diagnostic tooling for the global sched_ext subsystem, not scheduler-specific.
- Risks: tightly coupled to symbol/field names; any kernel internal rename or layout change breaks the script.
- Study notes: useful for understanding which sched_ext state is globally observable without touching BPF programs.
