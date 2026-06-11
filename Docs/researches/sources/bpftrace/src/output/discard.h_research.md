# Research: sources/bpftrace/src/output/discard.h

Source group: `group-004693-7f4c58ec77f1`
Grouped report: `Docs/researches/groups/group-004693-7f4c58ec77f1_research.md`

## `sources/bpftrace/src/output/discard.h`
- Purpose: null-object `Output` implementation that drops all events.
- Important symbols: `DiscardOutput` overrides every virtual method with no-ops.
- Dependencies: `output/output.h`.
- Integration role: sink for tests, benchmarks, or silent execution paths where output generation should be suppressed without conditional branches at call sites.
- Risks: total loss of diagnostics if used accidentally; no counters or tracing.
- Study notes: all parameters are explicitly marked `[[maybe_unused]]`, keeping warning-free header-only implementation.
