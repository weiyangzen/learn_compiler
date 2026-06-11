# Research: sources/binutils-gdb/gprofng/libcollector/collectorAPI.c

Source group: `group-000459-35d7849238cf`
Grouped report: `Docs/researches/groups/group-000459-35d7849238cf_research.md`

## `sources/binutils-gdb/gprofng/libcollector/collectorAPI.c`
- Purpose: Thin C/Fortran-facing API shim that forwards user calls into a loaded `libcollector` instance if present.
- Important symbols: lazily initialized function pointers `__real_collector_sample`, `__real_collector_pause`, `__real_collector_resume`, `__real_collector_terminate_expt`, `__real_collector_func_load`, and `__real_collector_func_unload`; `collectorAPI_initAPI()` resolves them with `dlopen(..., RTLD_NOLOAD)` and `dlsym`.
- Dependencies/integration: depends on `collectorAPI.h`, `gp-defs.h`, and `gp-experiment.h`; prefers an already loaded `SP_LIBCOLLECTOR_NAME`, otherwise falls back to `RTLD_DEFAULT`.
- Integration role: provides stable entrypoints `collector_pause`, `collector_resume`, `collector_sample`, `collector_terminate_expt`, `collector_func_load`, `collector_func_unload`, plus underscore-suffixed Fortran wrappers.
- Behavior notes: constructor `collectorAPI_init()` eagerly initializes the function table, but each call also uses `INIT_API`/`CALL_IF_REAL` for safety. If `libcollector` is absent, calls become no-ops.
- Risks/study notes: the Fortran wrapper copies sample names into a fixed 256-byte buffer and truncates silently. No locking protects `init_API` or pointer initialization, so this is minimal and likely assumes benign repeated initialization.
