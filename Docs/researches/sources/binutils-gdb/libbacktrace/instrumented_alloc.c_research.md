# Research: sources/binutils-gdb/libbacktrace/instrumented_alloc.c

Source group: `group-000510-c73b9192563c`
Grouped report: `Docs/researches/groups/group-000510-c73b9192563c_research.md`

## `sources/binutils-gdb/libbacktrace/instrumented_alloc.c`
- Purpose: test-only allocator shim that injects deterministic allocation failures into `alloc.c`.
- Important symbols/configuration: it includes `alloc.c` after redefining `malloc` and `realloc` to `instrumented_malloc` / `instrumented_realloc`; counters `nr_allocs` and `fail_at_alloc` drive failure injection; exported helpers are `at_fail_alloc_p`, `get_nr_allocs`, and `set_fail_at_alloc`.
- Dependencies: `alloc.c` implementation, `internal.h`, and standard allocation APIs.
- Integration role: lets tests exercise allocation-failure paths inside libbacktrace’s own allocator logic without modifying production code.
- Risks: global counters are process-wide and not thread-safe; only `malloc`/`realloc` inside included `alloc.c` are intercepted; allocation counting increments on successful `realloc` too, which tests must account for.
- Study notes: the include-time macro trick is the key design point here; it isolates instrumentation to one compilation unit.
