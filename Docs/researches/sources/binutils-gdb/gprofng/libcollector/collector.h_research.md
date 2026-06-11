# Research: sources/binutils-gdb/gprofng/libcollector/collector.h

Source group: `group-000459-35d7849238cf`
Grouped report: `Docs/researches/groups/group-000459-35d7849238cf_research.md`

## `sources/binutils-gdb/gprofng/libcollector/collector.h`
- Purpose: Internal header defining collector-wide APIs, extern globals, debug macros, symbol-versioning helpers, and integration points used across libcollector components.
- Important symbols/configuration: `GETRELTIME()`, `CALL_REAL`, `NULL_PTR`, `SYS_LIBC_NAME`, and `DCL_FUNC_VER` support time-relative logging and symbol-versioned libc interposition. `sp_state_t` declares the experiment lifecycle states.
- Dependencies/integration: pulls in `gp-defs.h`, `data_pckts.h`, `libcol_util.h`, and `collector_module.h`, then declares a large extern surface for mmap, line tracing, unwind, dispatcher, TSD, hardware counters, stack tracing, Java attach, and experiment lifecycle functions.
- ABI/tooling role: this is the main contract tying `collector.c` to the rest of libcollector; many functions are marked “will not be exported,” so it serves as an internal ABI map more than a public header.
- Debugging configuration: declares `__collector_dlog`, trace-level enums `DBG_LT0..DBG_LT4`, feature flags like `SP_DUMP_TIME` and `SP_DUMP_UNWIND`, and the `Tprintf/TprintfT` macro family gated by `DEBUG`.
- Risks/study notes: heavy use of global externs and function pointers means initialization order matters. The musl/non-musl split around `dlvsym` and `DCL_FUNC_VER` shows portability-sensitive interposition behavior concentrated here.
