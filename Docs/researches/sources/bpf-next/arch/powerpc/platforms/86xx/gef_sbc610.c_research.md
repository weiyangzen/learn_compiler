# Research: sources/bpf-next/arch/powerpc/platforms/86xx/gef_sbc610.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/86xx/gef_sbc610.c`
- Purpose/role: GE SBC610 board support, again following the GE board pattern of FPGA PIC, board regs, NVRAM, and NEC USB quirk.
- Key symbols/deps: `gef_sbc610_init_irq()`, `sbc610_regs`, `gef_sbc610_show_cpuinfo()`, `gef_sbc610_nec_fixup()`.
- Risks/study notes: very similar to SBC310/PPC9A, but board register semantics and USB port policy differ.
