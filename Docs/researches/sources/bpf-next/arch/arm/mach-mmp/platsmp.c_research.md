# Research: sources/bpf-next/arch/arm/mach-mmp/platsmp.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-mmp/platsmp.c`
- MMP3 SMP boot backend. It enables the SCU and boots secondaries by writing `secondary_startup` to `SW_BRANCH_VIRT_ADDR`, which the ROM on the second core apparently polls.
- Study note: no IPI is used here; boot protocol is just a non-zero branch address register.
