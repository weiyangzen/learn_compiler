# Research: sources/bpf-next/tools/perf/tests/stat.c

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/stat.c`
Unit tests for synthetic stat event emission/parsing. `has_term` scans `perf_record_stat_config` arrays; `process_stat_config_event`, `process_stat_event`, and `process_stat_round_event` validate fields after `perf_event__synthesize_*` helpers emit synthetic records; paired `test__synthesize_*` functions build input structures and assert round-tripping. Dependencies are perf synthetic-event helpers and stat record structs. Integration role is internal correctness coverage for stat metadata serialization. Study note: the tests validate both raw tagged terms and decoded `perf_stat_config`.
