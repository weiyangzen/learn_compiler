# Research: sources/bcc/examples/cpp/LLCStat.cc

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/examples/cpp/LLCStat.cc`
- Purpose: measures LLC reference/miss sampling and reports per-process, per-CPU hit ratios.
- Important symbols/deps: BPF perf-event handlers update `ref_count` and `miss_count` hashes keyed by `(cpu,pid,comm)`; userspace attaches hardware perf events, sleeps, detaches, then joins both tables to compute hit rate.
- Integration/risk/study: relies on hardware PMU event availability and sampling semantics; hit ratio is derived from sampled counts, not exact instruction-level accounting.
