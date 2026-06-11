# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-cpd.c

Source group: `group-003337-3e1148639615`
Grouped report: `Docs/researches/groups/group-003337-3e1148639615_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-cpd.c`
- Purpose: parser/validator/copy helper for CPD firmware packages containing manifest, metadata, and ISYS/PSYS binaries.
- Important symbols: CPD header/entry/metadata structs, `ipu7_cpd_validate_cpd_file()`, `ipu7_cpd_copy_binary()`.
- Dependencies: `ipu7.h`, `ipu7-cpd.h`, kernel memory/string helpers.
- Integration role: validates firmware package structure before boot/authentication and extracts named binaries into code regions.
- Risks: validation assumes exact entry count/layout (`CPD_ENTRY_NUM`); binary “online metadata” parsing depends on a fixed trailing text block size and line count; copy logic trusts `metadata->ipl.param[0]` and `[2]` as destination offset/entry point.
- Study notes: the parser is intentionally narrow: one manifest, two binaries, two metadata blocks.
