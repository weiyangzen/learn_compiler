# Research: sources/bcc/tests/python/test_percpu.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_percpu.py`
- Purpose: tests percpu array/hash declarations, percpu aggregation helpers, and custom reducers.
- Important symbols/configuration: `MONITORED_SYSCALL=b"execve"`; `BPF_PERCPU_ARRAY`, `BPF_PERCPU_HASH`; `stats_map.sum/average/max`; custom reducer in `test_struct_custom_func`.
- Dependencies: `bcc.BPF`, `multiprocessing`, `os`.
- Integration role: validates leaf-array marshaling for percpu maps and Python-side reduction across CPUs.
- Risks: `test_struct_custom_func` uses `reducer=lambda x,y: stats_map.sLeaf(...)` before `stats_map` is bound, relying on late closure behavior; the initialization loop `for i in ini: i = ...` does not mutate the array, so zero-init likely comes from default allocation.
- Study notes: useful for studying the difference between percpu scalar leaves and custom-struct reductions in BCC.
