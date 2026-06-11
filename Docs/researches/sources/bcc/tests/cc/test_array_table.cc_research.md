# Research: sources/bcc/tests/cc/test_array_table.cc

Source group: `group-000077-2e209b531abb`
Grouped report: `Docs/researches/groups/group-000077-2e209b531abb_research.md`

## `sources/bcc/tests/cc/test_array_table.cc`
- Purpose: exercises C++ `BPFArrayTable` and `BPFPercpuArrayTable` wrappers over BCC-defined `array` maps.
- Important symbols/config: inline BPF sources use `BPF_TABLE("array", ...)`, `BPF_PERCPU_ARRAY(...)`; tests cover `update_value`, `get_value`, `get_table_offline`, type mismatch throws, and `BPFTable::get_possible_cpu_count()`.
- Dependencies: `BPF.h`, Catch2, `<linux/version.h>`; percpu coverage is gated on kernel `>= 4.6.0`.
- Integration role: validates typed host-side map APIs and map-kind dispatch from `bpf.get_*_table(...)`.
- Risks/study notes: relies on out-of-range index failure semantics; one constructor explicitly disables the rw engine, so behavior differs from tests that depend on string formatting/parsing support.
