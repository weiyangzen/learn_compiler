# Research: sources/bpf-next/arch/arm/mach-mmp/addr-map.h

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-mmp/addr-map.h`
- Shared physical/virtual mapping constants for APB, AXI, PGU, and on-chip blocks like APMU/APBC/MPMU/CIU/SCU.
- Study note: these macros are heavily used by `common.c`, timer code, and MMP3 SMP bring-up to access MMIO without runtime discovery.
