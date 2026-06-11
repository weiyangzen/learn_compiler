# Research: sources/bpf-next/drivers/devfreq/event/exynos-nocp.h

Source group: `group-001256-9a950456fd41`
Grouped report: `Docs/researches/groups/group-001256-9a950456fd41_research.md`

## `sources/bpf-next/drivers/devfreq/event/exynos-nocp.h`
- Register/mask header for Exynos NoC Probe: defines offsets for control, period/alarm, and four counters plus bitfields for event source and alarm mode programming.
- Important configuration constants: `NOCP_CNT_SRC_INTEVENT_*` select monitored signal types (`BYTE`, `CYCLE`, `CHAIN`, etc.); `NOCP_MAIN_CTL_*` and `NOCP_CFG_CTL_*` gate probe enablement.
- Study note: ABI between `exynos-nocp.c` and hardware is entirely encoded here; review of counter-combine logic depends on understanding these chained counter definitions.
