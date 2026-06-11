# Research: sources/binutils-gdb/gprofng/libcollector/linetrace.c

Source group: `group-000462-59448436e022`
Grouped report: `Docs/researches/groups/group-000462-59448436e022_research.md`

## `sources/binutils-gdb/gprofng/libcollector/linetrace.c`
- Purpose: lineage/process-creation tracing for gprofng via libc interposition on `fork`/`vfork`/`exec*`/`posix_spawn*`/`system`/`popen`/`grantpt`/`ptsname`/`clone`, plus `set*id` warnings. It tracks descendant experiment names, decides whether to follow child images, and emits XML event records.
- Important state/symbols: global mode/state in `line_mode`, `user_follow_mode`, `line_key`, `java_mode`, `curr_lineage`, `new_lineage`, `linetrace_exp_dir_name`; lock-protected lineage counters `fork_linenum`/`clone_linenum`; many `__real_*` function pointers, including versioned GLIBC lookups for `popen`, `posix_spawn`, and `posix_spawnp`.
- Configuration/dependencies: consumes collector env vars such as `SP_COLLECTOR_FOLLOW_SPEC`, `SP_COLLECTOR_EXPNAME`, `SP_COLLECTOR_PARAMS`, `JAVA_TOOL_OPTIONS`; depends heavily on collector runtime helpers for env backup/update, logging, experiment open/close, TSD, timers/HWC suspension, mutexes, and debug printing. `descendants.h` appears to supply lineage/experiment naming constants.
- Integration role: `__collector_ext_line_init` and `__collector_ext_line_install` enable the facility for an experiment; prologue/epilogue helpers bracket interposed syscalls so collection can be paused, child experiments reopened, and lineage-change metadata logged consistently.
- Risks: `vfork()` is deliberately replaced with `fork()`, changing semantics/perf; follow checks are permissive on many failures (`stat`, `open`, PATH lookup), so collection may continue into unsupported children; `linetrace_follow_experiment()` compiles a regex but never `regfree()`s it; combo lineage currently hardcodes `"XXX"`; the code relies on global mutable state and reentrance guards around many async-sensitive paths.
- Study notes: `check_fd_dynamic()`/`path_collectable()` are the gatekeepers for “can this exec be followed”; `init_lineage_intf()` is ABI-relevant because it resolves symbol-version variants; `clone()` has a split path for `CLONE_VM` vs fork-like clones, with child setup delegated through `__collector_clone_fn`.
