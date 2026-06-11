# Research: sources/bpf-next/drivers/cpuidle/cpuidle-pseries.c

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpuidle/cpuidle-pseries.c`
Purpose: pSeries cpuidle driver that selects dedicated vs shared partition idle behavior, including snooze and CEDE states and firmware-assisted “extended CEDE” latency parsing. Important symbols: `snooze_loop()`, `dedicated_cede_loop()`, `shared_cede_loop()`, the RTAS `CEDE_LATENCY_TOKEN` parser, `fixup_cede0_latency()`, and `pseries_idle_probe()`. Integration/risk: strongly tied to partitioning mode (`lppaca_shared_proc()`), RTAS/system-parameter ABI, and timebase-based residency handling; firmware latency data can refine state tuning, but parsing errors simply leave conservative defaults. Study note: the CEDE-latency parsing path is the most unusual part and is specific to Power virtualization semantics rather than generic cpuidle design.
