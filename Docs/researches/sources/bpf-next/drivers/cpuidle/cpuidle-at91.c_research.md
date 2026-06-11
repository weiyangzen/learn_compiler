# Research: sources/bpf-next/drivers/cpuidle/cpuidle-at91.c

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpuidle/cpuidle-at91.c`
Purpose: tiny AT91 cpuidle driver exposing WFI plus a deeper RAM self-refresh standby state. Important symbols: `at91_standby` callback from platform data, `at91_enter_idle()`, and `at91_idle_driver` with `AT91_MAX_STATES = 2`. Integration/risk: entirely platform-data driven and built in; if `platform_data` is wrong, the deeper state path has no validation. Study note: a very small example of pre-DT cpuidle integration.
