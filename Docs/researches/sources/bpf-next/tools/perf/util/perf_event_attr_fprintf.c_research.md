# Research: sources/bpf-next/tools/perf/util/perf_event_attr_fprintf.c

Source group: `group-004557-7cae74de6851`
Grouped report: `Docs/researches/groups/group-004557-7cae74de6851_research.md`

## `sources/bpf-next/tools/perf/util/perf_event_attr_fprintf.c`
- Purpose: pretty-printer for `struct perf_event_attr`, including symbolic decoding of type/config/sample/read-format bitfields.
- Important symbols: `perf_event_attr__fprintf`, helpers `__p_sample_type`, `__p_branch_sample_type`, `__p_read_format`, `__p_type_id`, `__p_config_id`, and the stringify helpers for hardware/software/cache ids.
- Dependencies/integration: uses PMU lookup to print raw events with PMU context and tracepoint name resolution via `tracepoint_id_to_name`.
- Risks/study notes: output quality depends on PMU discovery and extended-type decoding; unknown values fall back to raw numeric/hex output, which is correct but less readable.
