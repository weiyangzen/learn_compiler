# Research: sources/bpf-next/tools/testing/selftests/timers/set-tz.c

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/timers/set-tz.c`
Purpose: checks that timezone metadata passed through `settimeofday(..., &tz)` is stored and validated correctly. Important symbols: `set_tz()`, `get_tz_min()`, `get_tz_dst()`, the valid range loop from `-15*60` to `<15*60`, and explicit invalid probes beyond both ±15h and ±24h. Dependencies/integration: uses legacy timezone fields from `gettimeofday()`/`settimeofday()` and kselftest pass/fail exits. Risks/study notes: it restores the original timezone on both pass and fail, but still mutates global state during the run.
