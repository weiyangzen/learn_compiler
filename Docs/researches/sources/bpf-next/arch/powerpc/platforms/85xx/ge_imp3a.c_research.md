# Research: sources/bpf-next/arch/powerpc/platforms/85xx/ge_imp3a.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/85xx/ge_imp3a.c`
- Purpose/role: GE IMP3A board support with MPIC + cascaded FPGA PIC, PCI-primary selection heuristic, board-register mapping, and custom `/proc/cpuinfo` fields.
- Key symbols/deps: global `imp3a_regs`, `gef_pic_init()`, `ge_imp3a_pci_assign_primary()`, `mmio_nvram_init()`, board register readers like `ge_imp3a_get_pcb_rev()`.
- Risks/study notes: board-identification helpers assume `imp3a_regs` mapped successfully; PCI-primary selection hardcodes a resource-address heuristic (`0x9000` low bits).
