# Research: sources/bpf-next/drivers/cpuidle/cpuidle-zynq.c

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/cpuidle/cpuidle-zynq.c`
- Purpose: Simple Zynq cpuidle driver offering WFI and a placeholder “RAM self refresh” state.
- Important symbols/config: `ZYNQ_MAX_STATES` is fixed at 2; `zynq_enter_idle()` currently only calls `cpu_do_idle()` with a comment for DDR self-refresh.
- Dependencies: ARM cpuidle core and platform-driver registration only.
- Integration role: probe logs startup and registers a static driver globally.
- Risks/study notes: the second state is effectively descriptive rather than fully implemented in visible code; residency/latency numbers exist, but no explicit DDR programming is shown here.
