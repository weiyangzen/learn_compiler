# Research: sources/bpf-next/arch/m68k/amiga/amiints.c

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/amiga/amiints.c`
- Purpose: Amiga custom-chip interrupt demultiplexing and controller setup.
- Important symbols: `amiga_irq_chip`, chained handlers `ami_int1/3/4/5`, and `amiga_init_IRQ()` which installs per-source IRQ controllers and CIA chained IRQs.
- Dependencies: uses Amiga custom registers (`amiga_custom`), IRQ numbering from `asm/amigaints.h`, PCMCIA/Gayle presence checks, and CIA init from `cia.c`.
- Integration role: translates shared custom interrupt request bits into Linux IRQs with `generic_handle_irq()`, while enabling the master interrupt bit and clearing pending state.
- Risks/study notes: per-level handlers read `intreqr & intenar`, acknowledge some sources directly, and intentionally leave serial receive ack to its driver. Shared/level behavior is hardware-specific, so ack sequencing is important.
