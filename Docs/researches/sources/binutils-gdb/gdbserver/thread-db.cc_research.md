# Research: sources/binutils-gdb/gdbserver/thread-db.cc

Source group: `group-000411-e6835de04767`
Grouped report: `Docs/researches/groups/group-000411-e6835de04767_research.md`

## `sources/binutils-gdb/gdbserver/thread-db.cc`
Purpose: Linux `gdbserver` integration with `libthread_db` for user-thread discovery, thread handles, TLS lookup, and cleanup around inferior processes using pthread/NPTL.

Important symbols/configuration:
- `struct thread_db` holds per-process `ps_prochandle`, `td_thragent_t *`, symbol lookup state, optional `dlopen` handle, and resolved `libthread_db` entry points.
- `thread_db_init`, `thread_db_detach`, `thread_db_mourn` are the lifecycle entry points.
- `find_one_thread`, `thread_db_find_new_threads`, `thread_db_notice_clone` populate/refresh `lwp_info` with `td_thrhandle_t` and `ti_tid`.
- `thread_db_get_tls_address` handles both normal TLS lookup (`td_thr_tls_get_addr`) and the static `-pthread` fallback (`td_thr_tlsbase` with module id `1`).
- Build-time split: `USE_LIBTHREAD_DB_DIRECTLY` uses direct linkage; otherwise it loads symbols with `dlopen`/`dlsym` and searches `LIBTHREAD_DB_SEARCH_PATH`.

Dependencies:
- Linux process/thread abstractions from `linux-low.h`, `nat/linux-procfs.h`, `gdb_proc_service.h`, `nat/gdb_thread_db.h`.
- Symbol lookup path via `look_up_one_symbol` and client-driven symbol cache timing.
- Current-thread/process switching via `scoped_restore_current_thread`, `switch_to_process`, `switch_to_thread`.

Integration role:
- Bridges kernel LWPs already known to `gdbserver` with libc thread metadata needed for TLS and thread handles.
- Uses `/proc/PID/task` when available to avoid risky `td_ta_thr_iter`; falls back to libthread_db iteration otherwise.
- Exposes monitor command `set libthread-db-search-path`.

Risks:
- Heavy dependence on inferior memory consistency; stale pthread structures can make iteration fail and trigger retries.
- TLS path assumes target addresses fit in host `psaddr_t`; comment explicitly says 32-bit debugger cannot inspect 64-bit TLS this way.
- Search-path handling intentionally ignores `$pdir`, so colocated inferior `libpthread` discovery is incomplete here.
- `find_one_thread`/clone handling depends on temporarily switching current inferior context correctly.

Study notes:
- Read this together with `gdb_proc_service` hooks: that is where libthread_db reads inferior memory/registers.
- The symbol prefetch model is important: after `thread_db_look_up_symbols`, cache misses are treated as real absence, not “ask GDB later”.
