# Research: sources/bpf-next/arch/arm64/include/asm/page-def.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/page-def.h`
- Purpose: minimal page-definition wrapper.
- Key symbols/config: only includes `linux/const.h` and `vdso/page.h`.
- Integration/risk/study: mostly an include boundary so page constants can be shared cleanly.
