# Research: sources/bcc/tests/python/test_usdt3.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_usdt3.py`
- Purpose: tests duplicate probe names across the main binary and linked shared objects.
- Important symbols/configuration: `record_val()` emits `test:probe` and `test_dup_name:probe`; `record_a`, `record_b`, and main all call into it; only `u.enable_probe("test:probe", ...)` is enabled.
- Dependencies: temp source generation, `gcc`, shared libraries, `LD_LIBRARY_PATH`, `bcc.BPF`, `USDT`.
- Integration role: verifies discovery/attachment of same USDT provider:probe across multiple ELF objects in one process.
- Risks: shell-driven build/cleanup via `os.system`; no assertions on `test_dup_name`, only on observed values 1/2/3 and absence of others.
- Study notes: this is the most targeted USDT symbol-discovery regression in the set.
