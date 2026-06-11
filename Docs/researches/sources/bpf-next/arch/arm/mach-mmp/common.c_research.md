# Research: sources/bpf-next/arch/arm/mach-mmp/common.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-mmp/common.c`
- Shared MMP mapping code. It installs fixed I/O windows, reads `MMP_CHIPID` early into exported `mmp_chip_id`, and adds the PGU mapping for MMP2/MMP3 in `mmp2_map_io()`.
- Dependencies: address-map macros and `linux/soc/mmp/cputype.h`. Study note: early chip-id capture is one reason this platform still uses classic mach map hooks.
