# Research: sources/bpf-next/drivers/perf/fujitsu_uncore_pmu.c

Source group: `group-002970-247df7ebefe4`
Grouped report: `Docs/researches/groups/group-002970-247df7ebefe4_research.md`

## `sources/bpf-next/drivers/perf/fujitsu_uncore_pmu.c`
Adds ACPI-described Fujitsu uncore PMUs for MAC and PCI blocks, each with 8 counters and distinct event catalogs. The driver is mostly self-contained: `struct uncore_pmu` tracks per-device state, `fujitsu_uncore_init()` resets/enables hardware, sysfs exposes a single `event` field plus device-specific `events` lists, and start/stop/update are straightforward register operations over `PM_EVCNTR`, `PM_EVTYPE`, and interrupt registers. Dependencies are ACPI UID parsing, platform MMIO/IRQ, perf, and CPU hotplug migration with NUMA-aware CPU selection. Integration role: probe picks MAC vs PCI by ACPI HID/match data, names the PMU from ACPI UID bitfields, requests IRQ, registers hotplug state, then registers perf. Risks/study notes: PMU advertises `PERF_PMU_CAP_NO_INTERRUPT` even though it requests/handles IRQs; `for_each_set_bit(idx, &status, ...)` operates on a scalar `long status`; name/UID decoding is ABI-relevant for userspace PMU naming.
