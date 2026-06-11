# Research: sources/bpf-next/arch/arm/mach-omap2/cm2xxx_3xxx.h

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/cm2xxx_3xxx.h`
Shared OMAP2/3 CM register offsets and inline MMIO helpers (`omap2_cm_read_mod_reg`, `omap2_cm_write_mod_reg`, RMW helpers, bitfield extractors). This is the foundational low-level dependency for both `cm2xxx.c` and `cm3xxx.c`, and indirectly for clockdomain backends that manipulate module registers. Study note: these helpers assume `cm_base` has already been initialized by `cm_common.c`; there is no local guard against an unset mapping.
