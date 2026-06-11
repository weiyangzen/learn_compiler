# Research: sources/binutils-gdb/gprofng/libcollector/descendants.h

Source group: `group-000460-51dd3b594080`
Grouped report: `Docs/researches/groups/group-000460-51dd3b594080_research.md`

## `sources/binutils-gdb/gprofng/libcollector/descendants.h`
Purpose: Shared declarations for process-lineage/environment management used around fork/exec/descendant tracking.

Important symbols/configuration:
- `line_mode_t` defines lineage recording states:
  - `LM_DORMANT`: preserve env vars, don’t record.
  - `LM_CLOSED`: clear env vars, don’t record.
  - `LM_TRACK_LINEAGE`: preserve env vars and record.
- Globals:
  - `user_follow_mode`
  - `java_mode`
  - `dbg_current_mode`
  - `line_key`
  - `sp_env_backup`
- Reentrancy macros built on thread-specific data:
  - `INIT_REENTRANCE`, `CHCK_REENTRANCE`, `PUSH_REENTRANCE`, `POP_REENTRANCE`
- Environment API declarations:
  - backup/save/update/unset/print/allocation helpers.

Dependencies:
- POSIX/libdl headers plus collector-local headers: `gp-defs.h`, `gp-experiment.h`, `collector.h`, `memmgr.h`, `cc_libcollector.h`, `tsd.h`.

Integration role:
- Defines the environment propagation contract used by `envmgmt.c`.
- Exposes TSD-based recursion guards for interposed descendant-related code.

Risks:
- Global mutable state (`sp_env_backup`, mode flags) suggests ordering and lifecycle sensitivity.
- Reentrancy macros assume `line_key` was created and TSD storage is valid.

Study notes:
- This header is mostly control-plane/state definition; the actual mutation logic is in `envmgmt.c`.
- The collector preserves its own env knobs across exec/follow operations rather than relying only on in-process state.
