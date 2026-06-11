# Research: sources/bpf-next/drivers/perf/Makefile

Source group: `group-002967-448983bcad4c`
Grouped report: `Docs/researches/groups/group-002967-448983bcad4c_research.md`

## `sources/bpf-next/drivers/perf/Makefile`
Purpose: maps Kconfig selections to object files/subdirectories.

Important symbols/configuration: `obj-$(CONFIG_...) += ...` entries show build products; relevant subset entries are `alibaba_uncore_drw_pmu.o`, `apple_m1_cpu_pmu.o`, `arm-cci.o`, `arm-ccn.o`, `amlogic/`, and many other PMU drivers. `CONFIG_MESON_DDR_PMU` delegates to the `amlogic` subdirectory.

Dependencies: Kbuild and the symbols defined in `drivers/perf/Kconfig` and child Kconfigs.

Integration role: final compile/link wiring for perf PMU drivers.

Risks: none in behavior; this file is purely build routing, but it is the authoritative answer to “what object exists for which config symbol”.

Study notes: use it with Kconfig to determine reachability of any driver without reading code.
