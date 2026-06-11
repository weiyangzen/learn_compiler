# Research: sources/bpf-next/arch/powerpc/platforms/86xx/gef_sbc310.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/86xx/gef_sbc310.c`
- Purpose/role: GE SBC310 board support analogous to PPC9A but with a different FPGA compatible and board register layout.
- Key symbols/deps: `gef_sbc310_init_irq()`, `sbc310_regs`, board ID/revision helpers, NEC USB fixup, `mpc86xx_time_init`.
- Risks/study notes: board-register interpretation is specific to this FPGA mapping; fixup only enables USB ports 1 and 2, unlike some other GE boards.
