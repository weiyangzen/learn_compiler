# Research: sources/bpf-next/arch/powerpc/platforms/85xx/mpc85xx_ds.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/85xx/mpc85xx_ds.c`
- Purpose/role: shared machine support for MPC8544 DS and MPC8572 DS boards.
- Key symbols/deps: `mpc85xx_ds_pic_init()`, `mpc85xx_ds_setup_arch()`, optional `MPIC_NO_RESET` for `"fsl,MPC8572DS-CAMP"`, `uli_init()`, `mpc85xx_8259_init()`.
- Risks/study notes: mixes MPIC, legacy i8259, PCI primary assignment, ULI southbridge init, and SMP; board behavior depends on both DT compatibility and optional PCI southbridge config.
