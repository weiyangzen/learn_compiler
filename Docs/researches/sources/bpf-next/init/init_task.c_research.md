# Research: sources/bpf-next/init/init_task.c

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/init/init_task.c`
- Purpose: static definition of PID 0/1 bootstrap task state and its companion signal/sighand/cred/group structures.
- Important symbols: `init_signals`, `init_sighand`, `init_groups`, `init_cred`, exported `init_task`, optional `init_shadow_call_stack`, and `init_thread_info` when `!CONFIG_THREAD_INFO_IN_TASK`.
- Dependencies/integration: pulls in scheduler, MM, FS, audit, NUMA, tracing, RCU, security, and many config-specific initializers/macros.
- Risks: this is structure-layout-sensitive kernel bootstrap state; every config block changes the static initializer surface. Reference counts are intentionally nontrivial (`init_groups` usage 2, `init_task` usage 2, `init_cred` usage 4) and should not be “simplified” casually.
- Study notes: best read alongside the definitions of `task_struct`, `signal_struct`, and `cred`; this file is mostly declarative initialization rather than logic.
