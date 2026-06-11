# Research: sources/bpf-next/arch/arm/mach-meson/platsmp.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-meson/platsmp.c`
- SMP and CPU hotplug implementation for Meson8/Meson8b. It maps SRAM/SCU/PMU blocks, writes secondary boot addresses into SRAM, manages reset controls and PMU bits to power up/down CPUs, and optionally powers off hotplugged cores.
- Dependencies: DT mappings, syscon regmap PMU access, reset-controller API, SCU helpers, and hotplug hooks. Risks/study notes: the boot sequence is generation-specific (`meson8` vs `meson8b`); hotplug kill paths poll PMU/SCU state with timeouts and rely on correct reset isolation ordering.
