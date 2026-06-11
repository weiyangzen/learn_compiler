# Research: sources/bpf-next/tools/perf/tests/sample-parsing.c

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/sample-parsing.c`
- Purpose: exhaustive serializer/parser round-trip test for `PERF_SAMPLE_*` payloads.
- Important symbols/config: `samples_same()` compares only fields enabled by `sample_type`/`read_format`; `do_test()` synthesizes a `PERF_RECORD_SAMPLE` with deterministic callchain, branch stack, raw data, regs, read group data, stack data, and aux payload, then parses it back with `evsel__parse_sample()`.
- Dependencies/integration: relies on `perf_event__sample_event_size()`, `perf_event__synthesize_sample()`, `__evsel__sample_size()`, and `perf_sample` memory ownership rules.
- Risks/study notes: the `PERF_SAMPLE_MAX` guard is important; if new sample bits are added, this test must be updated instead of silently passing. Branch-stack endianness is explicitly checked via hardcoded expected flag encodings.
