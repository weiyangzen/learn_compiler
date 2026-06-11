# Research: sources/bpftrace/src/benchmark.cpp

Source group: `group-004691-b2c47bf976bb`
Grouped report: `Docs/researches/groups/group-004691-b2c47bf976bb_research.md`

## `sources/bpftrace/src/benchmark.cpp`
- Purpose: benchmarks pass-manager stages using process CPU time and prints per-pass/aggregate statistics.
- Important symbols: `TimerError::log`, `processor_time()`, `delta()`, `benchmark()`.
- Dependencies: `ast::PassManager`, `PassContext`, AST cloning/restoration, `util::duration_str`.
- Integration role: developer tooling for measuring compiler/pass performance.
- Risks:
  - It re-runs passes on cloned AST state; passes that depend on external side effects or non-clonable state may benchmark oddly.
  - Aggregate variance is treated as sum of independent pass variances; useful operationally, not a rigorous end-to-end distribution.
