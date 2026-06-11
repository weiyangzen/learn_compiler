# Research: sources/bpf-next/arch/powerpc/platforms/86xx/gef_ppc9a.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/86xx/gef_ppc9a.c`
- Purpose/role: GE PPC9A board support with FPGA PIC cascade, board-register mapping, NVRAM init, `/proc/cpuinfo` enrichment, and NEC USB fixup.
- Key symbols/deps: `gef_ppc9a_init_irq()`, `gef_ppc9a_setup_arch()`, global `ppc9a_regs`, `gef_pic_init()`, `DECLARE_PCI_FIXUP_HEADER(... NEC_USB ...)`.
- Risks/study notes: all revision/geo-address helpers assume mapped FPGA regs; NEC fixup is board-guarded but otherwise writes hardcoded device config dwords.
