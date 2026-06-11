# Research: sources/binutils-gdb/gprofng/libcollector/envmgmt.c

Source group: `group-000460-51dd3b594080`
Grouped report: `Docs/researches/groups/group-000460-51dd3b594080_research.md`

## `sources/binutils-gdb/gprofng/libcollector/envmgmt.c`
Purpose: Manage collector-specific environment propagation and cleanup, especially around descendant processes and interposed `putenv`/`setenv`/`unsetenv`/`clearenv`.

Important symbols/configuration:
- Collector env variable groups:
  - `SP_ENV[]`: collector-private settings such as params, experiment name, follow spec, trace level.
  - `LD_ENV[]`: runtime-facing vars such as `LD_PRELOAD`, library path, `JAVA_TOOL_OPTIONS`.
  - parallel arrays `SP_PRELOAD`, `LD_PRELOAD`, `SP_LIBRARY_PATH`, `LD_LIBRARY_PATH`.
- Persistent state:
  - `sp_preloads[]`, `sp_libpaths[]`, `sp_env_backup`
  - counts such as `NUM_SP_ENV_VARS`, `NUM_LD_ENV_VARS`, etc.
- Core helpers:
  - `__collector_env_save_preloads()`
  - `__collector_env_backup()`, `__collector_env_backup_free()`
  - `__collector_env_allocate()`
  - `__collector_env_update()`
  - `__collector_env_unset()`
- String mutation helpers:
  - `env_prepend()`
  - `putenv_prepend()`
  - `env_strip()`
  - `env_ld_preload_strip()`
- Interposed weak aliases:
  - `putenv`, `setenv`, `unsetenv`, `clearenv` routed to collector wrappers.

Dependencies:
- `descendants.h` for shared mode/global declarations.
- Collector allocator/string/util wrappers through `CALL_UTIL`, `__collector_allocCSize`, `__collector_strdup`, etc.
- Environment constants/macros from included collector headers.

Integration role:
- Ensures descendant processes can keep or shed collector instrumentation depending on follow mode.
- Reinserts required preload/library/JVMTI options after environment mutations.
- Supports both whole-process `environ` mutation and caller-supplied `envp[]` arrays for exec-style flows.

Risks:
- `env_match()` looks suspicious: loop condition uses `__collector_strStartWith(envp[i], envvar)` and increments while true; correctness depends on that helper’s exact return convention.
- Environment stripping/prepending is substring-based, so partial-match false positives are possible.
- Comments explicitly note non-thread-safe paths.
- `__collector_env_unset(envp)` temporarily writes `"junk="` into `envp[idx]`, which is brittle if callers observe the array concurrently.

Study notes:
- There is a two-tier model: preserve collector-private `SP_*` vars, then derive outward-facing `LD_*`/`JAVA_TOOL_OPTIONS` entries from them.
- `user_follow_mode == FOLLOW_NONE` is the fast path that bypasses most reinjection logic.
- Backup/restore behavior differs depending on `allocate_env`: restore from live `environ` vs. from `sp_env_backup`.
