# Research: sources/bpftrace/src/output/text.cpp

Source group: `group-004693-7f4c58ec77f1`
Grouped report: `Docs/researches/groups/group-004693-7f4c58ec77f1_research.md`

## `sources/bpftrace/src/output/text.cpp`
- Purpose: human-readable output backend plus text emitters for all `Primitive`/`Value` forms.
- Important symbols: `TextEmitter<>` specializations; `TextOutput::map()` chooses layout by value kind; histogram rendering builds ASCII bars; timeseries rendering builds an inline graph; `runtime_error()` turns helper/runtime issues into source-located warnings.
- Dependencies: libbpf helper IDs, `log.h`, `util::hex_format_buffer`, `util::duration_str`, time helpers.
- Integration role: default CLI presentation layer for live tracing, diagnostics, tests, and benchmarks.
- Risks: many outputs include ANSI color sequences unconditionally in test summaries, unlike logging which has configurable colorization. Histogram/timeseries formatting assumes terminal-style fixed-width presentation.
- Study notes: tuple keys in map output strip outer parentheses for legacy formatting; `printf(errorf/warnf)` walks macro-expansion/source chains and logs “expanded from” frames.
