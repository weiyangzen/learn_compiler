# Research: sources/bpf-next/arch/mips/sgi-ip22/ip22-eisa.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip22/ip22-eisa.c`
- Purpose: minimal EISA-bus discovery and interrupt-cascade support for Indigo2.
- Key symbols: `decode_eisa_sig()`, `ip22_eisa_intr()`, `ip22_eisa_init()`, EIU register constants.
- Dependencies/integration: talks directly to EISA/8259/MC/IOC hardware, probes up to four slots, initializes the EISA interrupt unit and i8259 cascade, and requests `SGI_EISA_IRQ`.
- Risks/study notes: comments explicitly call support “very basic” and PIO-only. The interrupt handler trusts `EIU_INTRPT_ACK` to return a valid ISA/EISA IRQ and falls back to explicit PIC EOIs if not.
