# Research: sources/bpf-next/arch/arm/mach-mmp/mmp3.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-mmp/mmp3.c`
- DT machine descriptor for MMP3. It reuses `mmp2_map_io()` and sets explicit PL310 aux control values for write-allocate/data/instruction prefetch.
- Risks/study notes: the machine ID token is `MMP2_DT` even though the display name is “Marvell MMP3”, so readers should treat the macro name as historical, not semantic.
