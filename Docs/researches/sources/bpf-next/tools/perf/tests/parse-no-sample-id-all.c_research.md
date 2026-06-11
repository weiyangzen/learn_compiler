# Research: sources/bpf-next/tools/perf/tests/parse-no-sample-id-all.c

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/parse-no-sample-id-all.c`
- Purpose: regression test for parsing non-sample records when `sample_id_all` is not set, matching older kernel output.
- Important symbols: `process_event()` handles `PERF_RECORD_HEADER_ATTR` via `perf_event__process_attr()`, rejects user-defined record types, and parses other records with `evlist__parse_sample()` after `perf_sample__init(..., all=false)`. `test__parse_no_sample_id_all()` synthesizes two ATTR records plus one MMAP record.
- Dependencies/integration: uses perf test harness (`tests.h`), event parsing (`event.h`, `evlist.h`), and sample lifecycle helpers from `util/sample.h`; validates that evlist construction from ATTR records is sufficient for later MMAP parsing.
- Risks/study notes: tightly coupled to legacy “no appended id on non-sample events” behavior; failures here likely mean attr-to-evlist setup or sample tail parsing changed.
