# Research: sources/bpf-next/kernel/sched/stats.h

Source group: `group-003935-70fcd4a5fcaa`
Grouped report: `Docs/researches/groups/group-003935-70fcd4a5fcaa_research.md`

## `sources/bpf-next/kernel/sched/stats.h`
- Purpose: inline stats, sched-info, and PSI helpers plus schedstat enable/disable wrappers.
- Important symbols/configuration:
  - `schedstat_enabled()` is a static-key gate via `sched_schedstats`.
  - Update macros split into unconditional `__schedstat_*` and gated `schedstat_*`.
  - `__schedstats_from_se()` maps a `sched_entity` to either task stats or group-entity stats when `CONFIG_FAIR_GROUP_SCHED` is enabled.
  - PSI hooks: `psi_enqueue()`, `psi_dequeue()`, `psi_ttwu_dequeue()`, `psi_sched_switch()`.
  - Sched-info hooks under `CONFIG_SCHED_INFO`: `sched_info_enqueue/dequeue/arrive/depart/switch`.
- Dependencies: relies on types and helpers from `sched.h`, tracepoint-enabled tests, PSI symbols, and task/runqueue accessors.
- Integration role:
  - Central inline layer for low-overhead instrumentation paths in scheduler hot code.
  - PSI logic bridges scheduler enqueue/dequeue/switch events into pressure accounting.
- Risks:
  - Semantics differ sharply by config: entire subsystems become no-ops when disabled.
  - PSI migration vs sleep distinctions are delicate, especially for delayed dequeue and proxy-exec cases.
  - Tracepoints can require schedstats; `check_schedstat_required()` warns if instrumentation expectations are inconsistent.
- Study notes:
  - Read the PSI comments carefully; they explain why migration and sleep are treated differently.
  - The dual macro families are meant to keep hot-path overhead low when stats are off.
