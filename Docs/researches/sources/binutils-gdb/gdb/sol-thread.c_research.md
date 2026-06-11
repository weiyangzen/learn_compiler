# Research: sources/binutils-gdb/gdb/sol-thread.c

Source group: `group-000354-74054285cfa8`
Grouped report: `Docs/researches/groups/group-000354-74054285cfa8_research.md`

## `sources/binutils-gdb/gdb/sol-thread.c`
- Purpose: Solaris user-thread support layer that sits above procfs and below generic GDB target code, translating between Solaris user threads and LWPs through `libthread_db`.
- Main class is `sol_thread_target : target_ops`; it overrides thread-sensitive operations such as `wait`, `resume`, `fetch_registers`, `store_registers`, `thread_alive`, `update_thread_list`, `detach`, `mourn_inferior`, and `get_ada_task_ptid`.
- Dynamic dependency on `libthread_db.so.1` is resolved at runtime with `dlopen`/`dlsym`; all `td_*` entry points are stored as function pointers like `p_td_ta_new`, `p_td_thr_get_info`, `p_td_thr_getgregs`, etc.
- Key translation helpers are `thread_to_lwp` and `lwp_to_thread`, which map GDB `ptid_t` between Solaris thread IDs and kernel LWPs, including handling inactive/terminated threads.
- Lower-half `proc_service` callbacks (`ps_pdread`, `ps_lgetregs`, `ps_pglobal_lookup`, etc.) provide the services `libthread_db` expects; these mostly forward into normal GDB memory/register access.
- Activation path is `check_for_thread_db`, triggered from `sol_thread_new_objfile` observer after shared libraries are known; on success it pushes `sol_thread_ops` onto the target stack and refreshes thread state.
- Command integration adds maintenance command `info sol-threads`, implemented via `info_solthreads` and `info_cb`, iterating threads with `p_td_ta_thr_iter`.
- Important state is global/static: `main_ph`, `main_ta`, `sol_thread_active`; this reflects old target architecture and means support is per-current inferior/session, not nicely encapsulated.
- Risks: many functions call `error()` on mapping failures, so unexpected library/runtime states can abort user commands; global mutable state and runtime symbol resolution make this subsystem fragile and Solaris-specific.
- Study notes: understand the layering first: generic GDB thread ops -> `sol_thread_target` -> procfs target; then separately `libthread_db` -> `ps_*` callbacks -> GDB/procfs.
