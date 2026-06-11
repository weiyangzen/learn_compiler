# Research: sources/bpf-next/arch/powerpc/platforms/85xx/bsc913x_qds.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/85xx/bsc913x_qds.c`
- Purpose/role: machine definition for BSC9132 QDS; initializes MPIC, SMP, PCI primary host selection, and publishes common devices.
- Key symbols/deps: `define_machine(bsc9132_qds)`, `bsc913x_qds_pic_init()`, `bsc913x_qds_setup_arch()`, `mpc85xx_smp_init()`, `fsl_pci_assign_primary()`.
- Risks/study notes: thin board file; almost all behavior is delegated to common 85xx/PCI/MPIC infrastructure plus DT compatibility `"fsl,bsc9132qds"`.
