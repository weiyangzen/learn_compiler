# Research: sources/bpf-next/arch/powerpc/platforms/86xx/Makefile

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/86xx/Makefile`
- Purpose/role: object build map for 86xx platforms.
- Key symbols/deps: always builds `pic.o common.o`, optional `mpc86xx_smp.o`, per-board objects keyed off Kconfig.
- Risks/study notes: simple layout; common PIC is shared by most boards.
