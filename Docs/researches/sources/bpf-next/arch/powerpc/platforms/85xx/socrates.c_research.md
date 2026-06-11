# Research: sources/bpf-next/arch/powerpc/platforms/85xx/socrates.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/85xx/socrates.c`
- Purpose/role: Socrates board machine definition with cascaded custom FPGA PIC.
- Key symbols/deps: `socrates_pic_init()`, `socrates_fpga_pic_init(np)`, `fsl_pci_assign_primary()`, `define_machine(socrates)`.
- Risks/study notes: board IRQ functionality depends on the extra FPGA PIC node being present and correctly initialized.
