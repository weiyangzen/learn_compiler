# Research: sources/binutils-gdb/gdb/linux-thread-db.c

Source group: `group-000325-e4fda0afd030`
Grouped report: `Docs/researches/groups/group-000325-e4fda0afd030_research.md`

## `sources/binutils-gdb/gdb/linux-thread-db.c`
- Purpose: generic GNU/Linux `libthread_db` integration for pthread-aware debugging. It loads a host `libthread_db`, binds it to an inferior’s thread library, maps LWPs to user threads, resolves TLS, and adds a thread-aware target layer on top of the native Linux process target.
- Important symbols/config:
  - Target layer: `thread_db_target` overrides `wait`, `resume`, `detach`, `mourn_inferior`, `follow_exec`, `update_thread_list`, TLS lookup, thread-handle conversion, and display helpers.
  - Global config/state: `libthread_db_search_path`, `auto_load_thread_db`, `check_thread_db_on_load`, `libthread_db_debug`, `thread_db_list`, `thread_signals`.
  - Per-process state: `thread_db_info` stores dlopen handle, proc_service handle, `td_*` function pointers, thread agent, PID/workaround flags.
  - Per-thread cache: `thread_db_thread_info` caches `td_thrhandle_t`, logical thread id (`tid`), death state, serialized thread handle.
  - Loading/selection flow: `thread_db_load_search`, `try_thread_db_load`, `try_thread_db_load_1`, `$pdir`/`$sdir` resolution, `libpthread_objfile_p`.
  - Discovery/update flow: `thread_from_lwp`, `record_thread`, `thread_db_find_new_threads_*`, `find_new_threads_callback`.
  - Validation: `check_thread_db`, `check_thread_db_callback`, `maintenance_check_libthread_db`.
- Dependencies/integration:
  - Depends on `dlopen`/`dlsym`, glibc `libthread_db` ABI, Linux `/proc`, `linux-nat`/`linux-procfs`, namespace checks, objfile loading observers, and GDB proc-service glue.
  - Integrates through observers (`new_objfile`, `inferior_created`) and by pushing `the_thread_db_target` when activation succeeds.
  - TLS resolution bridges into GDB expression/value handling and falls back to beneath target when no thread_db data exists.
- Risks:
  - Highly sensitive to host `libthread_db` versus inferior `libpthread` compatibility; much of the loader logic exists to avoid silent ABI mismatch.
  - Thread iteration via `td_ta_thr_iter` is treated as risky because it walks inferior memory that may be corrupt or concurrently changing.
  - Namespace mismatch can make PID-based thread discovery unreliable; this is warned explicitly.
  - Several compatibility workarounds exist for old glibc/NPTL bugs and statically linked executables; failures can degrade to LWP-only debugging.
- Study notes:
  - The file’s architecture is layered: detect compatible `libthread_db`, bind it to a process, cache thread handles, then expose a target wrapper.
  - Key invariant: GDB ptids remain LWP-based; pthread `tid` is cached in private thread info so user-thread identity can appear/disappear without destabilizing ptids.
