# Research: sources/bcc/tests/python/test_lru.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_lru.py`
- Purpose: tests LRU hash and LRU percpu hash map semantics.
- Important symbols/configuration: `BPF_TABLE("lru_hash", ...)` and `BPF_TABLE("lru_percpu_hash", ...)`; `lookup_or_try_init`; Python reductions `sum`, `average`, `max`.
- Dependencies: `bcc.BPF`, `ctypes`, `multiprocessing`, `os`.
- Integration role: covers eviction behavior, map length expectations, percpu leaf initialization, and Python-side aggregation helpers for percpu maps.
- Risks: LRU eviction is intentionally nondeterministic in batch terms; the plain LRU test asserts `< 1024`, not exact size. Runtime activity depends on `clone` probe firing.
- Study notes: the percpu test is a compact example of initializing an entire percpu leaf array from Python.
