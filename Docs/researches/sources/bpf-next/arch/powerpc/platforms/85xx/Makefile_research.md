# Research: sources/bpf-next/arch/powerpc/platforms/85xx/Makefile

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/85xx/Makefile`
- Purpose/role: build map for 85xx platform objects.
- Key symbols/deps: conditional object inclusion by board config; notable shared pieces are `common.o`, `smp.o`, optional `mpc85xx_pm_ops.o`, and `obj8259-y` reuse for DS/P2020.
- Risks/study notes: `mpc85xx_pm_ops.o` is excluded when `CONFIG_FSL_CORENET_RCPM=y`, reflecting mutually exclusive PM backends.
