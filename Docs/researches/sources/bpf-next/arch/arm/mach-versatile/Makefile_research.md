# Research: sources/bpf-next/arch/arm/mach-versatile/Makefile

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-versatile/Makefile`
- Purpose: build wiring for all Versatile-family platforms and shared SMP/hotplug support.
- Important symbols/config: board objects for Versatile, Integrator AP/CP, RealView, VExpress, MPS2; shared SMP objects under `CONFIG_SMP`; special per-object flags for `spc.o` and `tc2_pm.o`.
- Dependencies/integration: VExpress uses `v2m.o` as base plus optional SPC/TC2 PM; RealView/VExpress have extra SMP variants.
- Risks/study notes: many boards share common SMP primitives, so runtime DT `enable-method` and machine match selection matter.
