# Research: sources/bpf-next/tools/testing/selftests/turbostat/smi_aperf_mperf.py

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/turbostat/smi_aperf_mperf.py`
Purpose: checks that selected derived turbostat columns (`SMI`, `Avg_MHz`, `Busy%`, `Bzy_MHz`, optionally `IPC`) work under MSR-backed and perf-backed collection modes. Important symbols: `check_perf_access()`, `check_msr_access()`, `turbostat_counter_source_opts` with `--no-perf`/`--no-msr`, and `EXPECTED_COLUMNS_DEBUG_DEFAULT`. Dependencies/integration: requires `turbostat`, `timeout`, optionally `/dev/cpu/*/msr`, and optionally `perf`; it probes capabilities before running. Risks/study notes: CPU selection via `sched_getcpu()` through `ctypes.CDLL(None)` is intentionally hacky, and coverage shrinks dynamically when access paths are unavailable.
