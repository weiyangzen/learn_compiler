# Research: sources/bpf-next/kernel/trace/rv/monitors/deadline/deadline.c

Source group: `group-003944-749dc40fd0b8`
Grouped report: `Docs/researches/groups/group-003944-749dc40fd0b8_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/deadline/deadline.c`
- Purpose: registers a top-level RV monitor named `"deadline"` that groups several deadline scheduler specifications.
- Important symbols: global `struct rv_monitor rv_deadline`; exported-use global `struct sched_class *rv_ext_sched_class`; init/exit functions `register_deadline()` and `unregister_deadline()`.
- Behavior: the monitor itself has metadata only; `.enable`, `.disable`, and `.reset` are all `NULL`, and `.enabled` starts at 0. Init registers it with `rv_register_monitor(&rv_deadline, NULL)`.
- Integration with scheduler internals: if `CONFIG_SCHED_CLASS_EXT` is enabled, init resolves `ext_sched_class` dynamically via `kallsyms_lookup_name()` and stores it in `rv_ext_sched_class` for other monitors.
- Dependencies: RV core API (`linux/rv.h`), kallsyms, scheduler class types from included headers and local `"deadline.h"`.
- Risks/study notes: use of `kallsyms_lookup_name()` implies dependence on symbol availability and naming; failure is non-fatal but logged, so some sub-monitors may degrade silently except for the warning.
