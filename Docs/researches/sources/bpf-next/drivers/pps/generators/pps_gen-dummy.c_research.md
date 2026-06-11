# Research: sources/bpf-next/drivers/pps/generators/pps_gen-dummy.c

Source group: `group-003112-71a1b02a8778`
Grouped report: `Docs/researches/groups/group-003112-71a1b02a8778_research.md`

## `sources/bpf-next/drivers/pps/generators/pps_gen-dummy.c`
Purpose: debug generator that never emits a real pulse but reports random-delay “missed pulse” events. Important symbols: `get_random_delay()`, `pps_gen_ktimer_event()`, `pps_gen_dummy_get_time()`, `pps_gen_dummy_enable()`, and `pps_gen_dummy_info`. Dependencies/integration: uses generator core registration and emits `PPS_GEN_EVENT_MISSEDPULSE` through `pps_gen_event()`. Risks/study notes: this is intentionally synthetic; enable/disable is timer-based and uses system real time.
