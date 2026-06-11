# Research: sources/bcc/tests/python/test_tools_memleak_leaker_app.c

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_tools_memleak_leaker_app.c`
- Purpose: helper binary that intentionally leaks memory through multiple libc allocation APIs.
- Important symbols/configuration: `generate_leak(kind, amount)` branches on `malloc`, `calloc`, `realloc`, `posix_memalign`, `valloc`, `memalign`, `pvalloc`, `aligned_alloc`, and a `no_leak` path.
- Dependencies: libc allocation APIs, stdin `read()` synchronization.
- Integration role: deterministic target for `test_tools_memleak.py`; it waits on stdin so the tracer can attach first.
- Risks: uses deprecated/nonportable allocators like `valloc`, `pvalloc`, `memalign`; return values are printed but not validated.
- Study notes: intentionally simple; the only test contract is “emit exactly one large outstanding allocation.”
