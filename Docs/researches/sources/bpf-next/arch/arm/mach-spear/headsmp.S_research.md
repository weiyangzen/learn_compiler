# Research: sources/bpf-next/arch/arm/mach-spear/headsmp.S

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-spear/headsmp.S`
Secondary CPU holding-pen entry for SPEAr13xx: loop until `spear_pen_release` matches hardware CPU ID, re-enable coherency, then branch to `secondary_startup`. Integration depends on `spear_pen_release` living in globally visible memory; risk is the classic holding-pen fragility also acknowledged elsewhere.
