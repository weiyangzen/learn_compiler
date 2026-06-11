# Research: sources/bpf-next/arch/x86/kernel/itmt.c

Source group: `group-000930-b41cee96495a`
Grouped report: `Docs/researches/groups/group-000930-b41cee96495a_research.md`

## `sources/bpf-next/arch/x86/kernel/itmt.c`
- Purpose: x86-side scheduler support for Intel Turbo Boost Max Technology 3.0; exposes per-CPU priority and a runtime enable switch so scheduler domain rebuilding can reflect asymmetric turbo capacity.
- Key symbols/config: `sched_core_priority` per-CPU storage, `sched_itmt_capable`, `sysctl_sched_itmt_enabled`, `sched_set_itmt_support()`, `sched_clear_itmt_support()`, `sched_set_itmt_core_prio()`, `arch_asym_cpu_priority()`. Debugfs files are `sched_itmt_enabled` and `sched_core_priority` under `arch_debugfs_dir`.
- Dependencies/integration: relies on debugfs helpers, `x86_topology_update`, `rebuild_sched_domains()`, and an external pstate/driver path that first programs priorities then calls `sched_set_itmt_support()`.
- Risks/study notes: enable/disable paths are mutex-serialized but create one debugfs file with `_unsafe`; support setup partially succeeds if first debugfs file is created and second fails; comments explicitly state priority changes do not require sched-domain rebuilds.
