# Research: sources/bpf-next/arch/powerpc/platforms/85xx/c293pcie.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/85xx/c293pcie.c`
- Purpose/role: machine definition for C293 PCIE board.
- Key symbols/deps: `define_machine(c293_pcie)`, `c293_pcie_pic_init()`, `c293_pcie_setup_arch()`, `fsl_pci_assign_primary()`, MPIC.
- Risks/study notes: `BUG_ON(mpic == NULL)` makes IRQ init non-recoverable; otherwise board file is straightforward glue.
