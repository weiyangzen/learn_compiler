# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/generic_events_valid_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/generic_events_valid_test.c`
Purpose: validates which `PERF_TYPE_HARDWARE` generic events are accepted on POWER9 vs POWER10/11. Important symbols/config: repeated `event_init_opts(..., PERF_TYPE_HARDWARE, ...)` opens for each generic counter kind; skips generic-compat PMU. Integration role: checks platform PMU driver’s generic-event map, not raw-event encoding. Risks/study notes: the file inconsistently uses `mfspr(SPRN_PVR)` directly for POWER10/11 checks but `PVR_VER()` elsewhere, which is worth reviewing because other tests consistently compare version fields.
