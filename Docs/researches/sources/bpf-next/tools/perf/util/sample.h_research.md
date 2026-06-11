# Research: sources/bpf-next/tools/perf/util/sample.h

Source group: `group-004559-97d2c7a5bfa4`
Grouped report: `Docs/researches/groups/group-004559-97d2c7a5bfa4_research.md`

## `sources/bpf-next/tools/perf/util/sample.h`
- Purpose: defines `struct perf_sample` and related substructures for normalized decoded sample data.
- Important symbols: `regs_dump`, `stack_dump`, `sample_read[_value]`, `aux_sample`, `simd_flags`, helpers `sample_read_value_size()`, `next_sample_read_value()`, `sample_read_group__for_each`, `perf_sample__synth_ptr()`.
- Dependencies/config: Linux perf ABI plus forward declarations for perf runtime types.
- Integration role: central data contract used after parsing variable-length perf ring-buffer/file events into a stable in-memory representation.
- Risks: many fields are pointers into original event storage with shorter lifetime than the struct implies; correct ownership requires callers to pair `perf_sample__init/exit()` and avoid extending sample lifetime beyond backing event.
- Study notes: comments are unusually detailed and explain ownership/lifetime semantics; `raw_data` alignment note explains why synthesized data access subtracts 4 bytes.
