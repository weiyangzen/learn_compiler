# Research: sources/bpf-next/tools/perf/builtin-list.c

Source group: `group-004442-d89392ff9761`
Grouped report: `Docs/researches/groups/group-004442-d89392ff9761_research.md`

## `sources/bpf-next/tools/perf/builtin-list.c`
- Purpose: implements `perf list`, printing available events, PMUs, SDT probes, metrics, and metric groups in text or JSON.
- Important symbols:
  - `struct print_state` carries filters and output mode; `struct json_print_state` extends it with separator state.
  - `default_print_event()` / `default_print_metric()` emit human-readable output.
  - `json_print_event()` / `json_print_metric()` emit JSON objects.
  - `fix_escape_fprintf()` performs minimal JSON-safe escaping for formatted fields.
  - `cmd_list()` parses options and dispatches to PMU/event/metric printers.
- Configuration:
  - Filters include `--unit`, hidden `--cputype`, arbitrary event glob arguments, `--deprecated`, `--details`, `--long-desc`, and JSON mode.
  - `exclude_abi` suppresses PMUs with ABI event types `< PERF_TYPE_MAX` except raw.
  - `default_skip_duplicate_pmus()` changes duplicate-PMU suppression behavior depending on `long_desc`.
- Dependencies:
  - Relies on `print_events`, `perf_pmus__print_pmu_events`, `print_sdt_events`, `metricgroup__print`, and optional libpfm support.
  - Uses pager helpers and string utilities like `strglobmatch`.
- Integration role:
  - This is mostly a presentation/orchestration layer over perf’s PMU and metric enumeration subsystems.
  - It supports both broad listing and filtered lookup by topic/name/pattern.
- Risks:
  - Output mode state is mutable and reused across argument iterations; bugs here would surface as filtering/duplication issues.
  - JSON escaping is custom and limited to the explicit `%S` pathway.
  - `fopen(output_path, "w")` is unchecked for failure after assignment to `ps->fp`.
- Study notes:
  - The main logic is in `cmd_list()` argument classification; actual event discovery lives in called utility layers.
  - Compare `default_print_*` and `json_print_*` to see the exact data model exposed to users.
