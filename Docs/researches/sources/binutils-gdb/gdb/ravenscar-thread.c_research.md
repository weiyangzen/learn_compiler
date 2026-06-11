# Research: sources/binutils-gdb/gdb/ravenscar-thread.c

Source group: `group-000345-355d4bc9280d`
Grouped report: `Docs/researches/groups/group-000345-355d4bc9280d_research.md`

## `sources/binutils-gdb/gdb/ravenscar-thread.c`
- Purpose: thread-stratum target for Ada Ravenscar runtimes on bare-metal targets, projecting Ada tasks as GDB threads even when the underlying target only exposes CPU threads.
- Important symbols/config: `ravenscar_thread_target`; runtime symbol names `__gnat_running_thread_table`, `system__tasking__debug__known_tasks`, `system__tasking__debug__first_task`, `system__bb__threads__initialize`; setting `ravenscar_task_support`; per-target CPU mapping `m_cpu_map`.
- Key implementation points: Ravenscar task PTIDs are `(pid,0,tid)` while CPU/base threads are `(pid,lwp,0)`; `get_base_thread_from_ravenscar_task` maps task->CPU thread; `wait`/`resume` proxy events through the base thread while retargeting current task; `update_thread_list` populates task threads from Ada runtime data; register access for suspended tasks reads/writes saved context in memory through `ravenscar_arch_ops`, with special handling for lazy FP state via `get_fpu_state`.
- Dependencies/integration: depends on Ada task helpers (`ada_get_task_info_from_ptid`, `iterate_over_live_ada_tasks`, `ada_get_tcb_types_info`), target stack layering, regcache, minimal symbols, and inferior-created observer hookup in `INIT_GDB_FILE (ravenscar)`.
- Risks: implementation assumes LWP==CPU number for underlying remote threads and specific GNAT runtime symbols/layouts; several operations read inferior memory while in target methods, so reentrancy is carefully but not trivially avoided; FP handling depends on architecture-specific offsets and lazy-FPU conventions.
- Study notes: the central model is “task threads are synthetic, CPU threads are real.” Read `fetch_registers`/`store_registers` together with `ravenscar_arch_ops` in the header.
