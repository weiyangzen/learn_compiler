# Research: sources/bpf-next/tools/testing/selftests/turbostat/added_perf_counters.py

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/turbostat/added_perf_counters.py`
Purpose: validates that `turbostat --add perf/...` exposes expected extra columns for accessible perf counters, both normal and `--debug` modes. Important symbols: `PerfCounterInfo`, `PERF_COUNTERS_CANDIDATES`, `check_perf_access()`, `gen_user_friendly_cmdline()`, `check_columns_or_fail()`, and synthesized turbostat `--add` IDs keyed by scope/type/name. Dependencies/integration: external `perf`, `turbostat`, and `timeout` binaries; uses `subprocess.run` and checks header rows only. Risks/study notes: accessibility is inferred by trial `perf stat`, partial hardware support downgrades coverage to a warning, and `pread` is imported but unused.
