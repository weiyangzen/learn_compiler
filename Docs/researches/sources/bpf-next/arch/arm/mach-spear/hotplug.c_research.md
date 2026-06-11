# Research: sources/bpf-next/arch/arm/mach-spear/hotplug.c

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-spear/hotplug.c`
SPEAr13xx CPU hotplug low-power path: disable caches/coherency, spin in WFI until `spear_pen_release` matches, then restore coherency and optionally warn about spurious wakeups. It depends on the same holding-pen variable as SMP boot; study note is that this is CPU-local shutdown only, not platform power gating.
