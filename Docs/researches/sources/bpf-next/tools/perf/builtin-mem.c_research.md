# Research: sources/bpf-next/tools/perf/builtin-mem.c

Source group: `group-004442-d89392ff9761`
Grouped report: `Docs/researches/groups/group-004442-d89392ff9761_research.md`

## `sources/bpf-next/tools/perf/builtin-mem.c`
- Purpose: implements `perf mem record` and `perf mem report`, including raw sample dumping and automatic sort-key construction for memory-access profiling.
- Important symbols:
  - `struct perf_mem` stores mode flags such as operation type, physical address inclusion, page-size inclusion, and raw-dump mode.
  - `parse_record_events()` configures PMU-specific memory event selection.
  - `__cmd_record()` synthesizes a `perf record` argv with memory event arguments from `perf_mem_events__record_args()`.
  - `report_raw_events()` opens a perf session and prints decoded raw memory samples.
  - `get_sort_order()` derives report sort columns from operation type and extra flags.
- Configuration:
  - Supported sampling ops are `load` and `store`, parsed by `parse_mem_ops()`.
  - `--phys-data` and `--data-page-size` affect both recording and reporting columns.
  - `--type-profile` forces inclusion of `type` in report sorting.
  - CPU filtering is supported in both record and raw-report paths.
- Dependencies:
  - Uses perf mem-event PMU helpers (`perf_mem_events_find_pmu`, `perf_pmu__mem_events_*`), auxtrace/itrace synthesis, symbol/map resolution, and generic `cmd_record`/`cmd_report`.
  - Raw dump relies on `machine__resolve()` and prints `sample->data_src`, `weight`, addresses, optional physical/page-size metadata.
- Integration role:
  - Acts mostly as a thin frontend that parameterizes generic perf record/report behavior for memory events.
  - Raw report mode bypasses generic `cmd_report` and processes the session directly.
- Risks:
  - Record argument sizing is manual and depends on PMU count and option combinations.
  - Raw dump path mutates `symbol_conf.field_sep` when none is set.
  - Report sorting is assembled as a string; unsupported combinations defer to downstream handling.
- Study notes:
  - The code splits cleanly into synthesized `record`, raw session processing, and delegated `report`.
  - `report_raw_events()` is the best place to see exactly what fields perf considers part of a memory sample.
