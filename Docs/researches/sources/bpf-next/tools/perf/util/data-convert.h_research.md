# Research: sources/bpf-next/tools/perf/util/data-convert.h

Source group: `group-004549-20d1e98525b2`
Grouped report: `Docs/researches/groups/group-004549-20d1e98525b2_research.md`

## `sources/bpf-next/tools/perf/util/data-convert.h`
- Purpose: tiny shared interface for perf-data conversion backends.
- Important symbols/config:
  - `struct perf_data_convert_opts` carries CLI-facing options: `force`, `all`, `tod`, `time_str`.
  - Declares `bt_convert__perf2ctf()` behind `HAVE_LIBBABELTRACE_SUPPORT` and unconditional `bt_convert__perf2json()`.
- Dependencies: standard `stdbool.h`; build-time feature macros control available backends.
- Integration role: common contract between higher-level conversion command code and specific exporters.
- Risks:
  - Minimal interface means backend-specific limitations are not encoded here; callers must know that JSON ignores some flags.
- Study notes:
  - Parameter name `to_ctf` in the JSON prototype is a naming artifact, not a semantic difference.
