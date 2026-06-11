# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/blacklisted_events_test.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/blacklisted_events_test.c`
Purpose: verifies Power9 DD2.1/DD2.2 blacklisted raw events are rejected by `perf_event_open`. Important symbols/config: blacklist arrays `blacklist_events_dd21/dd22`, `check_for_power9_version()`, `PVR_POWER9_CUMULUS`, and loops over `event_init()+event_open()`. Dependencies: `event.h`, `sampling_tests/misc.h`, and platform/PVR macros from shared helpers. Integration role: regression coverage for model-specific PMU driver deny-lists. Risks/study notes: logic depends on global `pvr` set by `platform_check_for_tests()` and uses non-obvious `pvr_min` gating, so ordering matters.
