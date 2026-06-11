# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-cpd.h

Source group: `group-003337-3e1148639615`
Grouped report: `Docs/researches/groups/group-003337-3e1148639615_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-cpd.h`
- Purpose: public CPD helper API.
- Important symbols: `ipu7_cpd_validate_cpd_file()`, `ipu7_cpd_copy_binary()`.
- Integration role: thin declaration layer for firmware-loading code.
- Risks: none in the header; semantics are entirely in the C file.
- Study notes: this is the boundary between generic firmware acquisition and IPU7-specific package interpretation.
