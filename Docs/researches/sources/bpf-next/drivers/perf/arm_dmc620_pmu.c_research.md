# Research: sources/bpf-next/drivers/perf/arm_dmc620_pmu.c

Source group: `group-002968-059ec8e8f360`
Grouped report: `Docs/researches/groups/group-002968-059ec8e8f360_research.md`

## `sources/bpf-next/drivers/perf/arm_dmc620_pmu.c`
- Purpose: perf PMU driver for the Arm DMC-620 memory controller PMU, exposing masked/matched address/event counters split across `clkdiv2` and `clk` domains.
- Important symbols/configuration: `struct dmc620_pmu`, shared `struct dmc620_pmu_irq`; sysfs event attrs encode `eventid` and `clkdiv2`; perf format ABI spans `config`=`mask`, `config1`=`match`, `config2`=`invert/incr/event/clkdiv2`; counter programming goes through `dmc620_event_to_counter_control()` and per-counter mask/match/control/value registers.
- Dependencies/integration: platform + ACPI only in this snippet, perf uncore APIs, shared IRQ objects across PMUs on the same interrupt, CPU hotplug migration for the preferred servicing CPU, RCU-protected PMU lists per IRQ.
- Risks/constraints: hardware cannot atomically disable all counters, so the driver restricts groups to at most one hardware event; IRQ handler disables/re-enables every live event around overflow processing to avoid races; shared IRQ lifecycle is nontrivial and uses refcount + global lists; counters are treated as 32-bit with reload at `0x80000000`.
- Study notes: the distinctive part is the IRQ-sharing layer (`dmc620_pmu_irq`) separate from PMU instances. Address mask/match programming is part of the user ABI, so any format change is externally visible.
