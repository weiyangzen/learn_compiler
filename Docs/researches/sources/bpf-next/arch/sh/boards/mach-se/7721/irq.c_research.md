# Research: sources/bpf-next/arch/sh/boards/mach-se/7721/irq.c

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-se/7721/irq.c`
Purpose: very small INTC registration for the SE7721 MRSHPC interrupt line. Important symbols: one source enum (`MRSHPC`), a priority-register descriptor over `FPGA_ILSR6`, and `init_se7721_IRQ()` which also adjusts `PPCR` before registering the controller and setting IRQ priority. Dependencies/integration: machine vector hooks here. Risks/study: only the PCMCIA/CF path is surfaced; PPCR modification is part of IRQ muxing, not generic pin setup.
