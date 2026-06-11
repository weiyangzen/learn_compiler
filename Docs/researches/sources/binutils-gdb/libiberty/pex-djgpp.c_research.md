# Research: sources/binutils-gdb/libiberty/pex-djgpp.c

Source group: `group-000524-e0d8c10df1b1`
Grouped report: `Docs/researches/groups/group-000524-e0d8c10df1b1_research.md`

## `sources/binutils-gdb/libiberty/pex-djgpp.c`
- Purpose: DJGPP backend for the `pex` API, using synchronous `spawn*` execution and temp files because DJGPP lacks pipe support here.
- Important symbols/configuration: backend callback table `funcs`, exported `pex_init`, and static callbacks `pex_djgpp_open_read`, `pex_djgpp_open_write`, `pex_djgpp_exec_child`, `pex_djgpp_close`, `pex_djgpp_wait`. `PEX_USE_PIPES` is forcibly cleared.
- Dependencies: `pex-common.h`, DOS/Unix-ish I/O APIs (`open`, `close`, `dup`, `dup2`), `spawnv/spawnvp/spawnve/spawnvpe`, and `XRESIZEVEC`.
- Integration role: plugs into `pex_init_common`; execution is logically asynchronous to the common layer but physically already completed, so `wait` just replays cached statuses from `obj->sysdep`.
- Risks: redirection mutates the parent standard descriptors around `spawn*`; error paths before restoration can leave the process in a bad stdio state. No pipe support means callers relying on streaming semantics degrade to temp-file mode only.
- Study notes: returned `pid_t` is synthetic (`obj->count` index), not an OS PID. `pex_djgpp_wait` zeroes timing data because this backend does not collect per-process resource usage.
