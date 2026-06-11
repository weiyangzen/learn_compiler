# Research: sources/bpf-next/arch/arm/mach-mmp/Makefile

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-mmp/Makefile`
- Builds shared `common.o` and `time.o`, optional `platsmp.o` for `MACH_MMP3_DT`, and DT machine files for MMP/MMP2/MMP3 depending on config.
- Integration role: timekeeping is shared across the family.
