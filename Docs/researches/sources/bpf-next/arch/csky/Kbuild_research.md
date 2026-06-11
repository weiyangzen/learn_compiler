# Research: sources/bpf-next/arch/csky/Kbuild

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/Kbuild`
- Purpose: top-level csky build inclusion file.
- Key symbols: `obj-y += kernel/ mm/`, `subdir- += boot`.
- Dependencies/integration: ensures core kernel/mm subdirs are built and boot is included for cleaning.
- Risks: none beyond standard kbuild wiring.
- Study notes: purely structural.
