# Research: sources/bpf-next/kernel/sched/ext.h

Source group: `group-003933-1be54b3e3075`
Grouped report: `Docs/researches/groups/group-003933-1be54b3e3075_research.md`

## `sources/bpf-next/kernel/sched/ext.h`
- Purpose: public-ish scheduler-ext hook surface for core scheduler code. It exposes lifecycle, tick, rq state, fork, setscheduler, idle-update, and cgroup/group-scheduling entry points used by the rest of `kernel/sched/`.
- Important symbols:
  - Core hooks: `scx_tick()`, `scx_pre_fork()`, `scx_fork()`, `scx_post_fork()`, `scx_cancel_fork()`, `scx_rq_activate()`, `scx_rq_deactivate()`, `init_sched_ext_class()`.
  - Policy helpers: `scx_check_setscheduler()`, `task_should_scx()`, `scx_allow_ttwu_queue()`, `task_on_scx()`, `scx_cpuperf_target()`.
  - Idle bridge: `__scx_update_idle()` plus gated wrapper `scx_update_idle()`.
  - Group/cgroup hooks behind `CONFIG_CGROUP_SCHED && CONFIG_EXT_GROUP_SCHED`.
- Configuration model: almost everything is compiled away behind `CONFIG_SCHED_CLASS_EXT`; the `#else` path provides no-op or permissive inline stubs so the rest of the scheduler can call SCX hooks unconditionally.
- Dependencies/integration: depends on core scheduler types like `struct rq`, `task_struct`, `task_group`, `cgroup_taskset`, and global SCX state such as `scx_enabled()` and `ext_sched_class`.
- Risks:
  - Behavior changes sharply by Kconfig; callers must understand that return values like `scx_can_stop_tick()` and `scx_allow_ttwu_queue()` default to permissive behavior when SCX is off.
  - `task_on_scx()` and `scx_cpuperf_target()` are only meaningful when `scx_enabled()` is true.
- Study notes: this header is the thin integration seam between generic scheduler code and the sched_ext implementation; read it first to see what the core expects SCX to provide.
