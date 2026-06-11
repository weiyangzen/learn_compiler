# Research: sources/bpf-next/arch/arm/mach-spear/generic.h

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-spear/generic.h`
Shared SPEAr declarations for timer setup, mapping, restart, PL022/PL080 platform data, and SPEAr13xx SMP entry points. It is the interface layer tying SoC files to common infrastructure; note the global `spear_pen_release` used by assembly and hotplug paths.
