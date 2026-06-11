# Research: sources/bpf-next/arch/mips/bcm63xx/cs.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm63xx/cs.c`
Purpose: chip-select programming API for MPI/PCMCIA/flash windows. Important symbols: exported `bcm63xx_set_cs_base()`, `bcm63xx_set_cs_timing()`, `bcm63xx_set_cs_param()`, `bcm63xx_set_cs_status()`. Dependencies: MPI CS base/control register macros, spinlock, power-of-two validation via `roundup_pow_of_two`/`ilog2`. Integration: used by PCMCIA setup and potentially other external bus consumers. Risks/study notes: accepted CS range is hardcoded 0..6; param API explicitly rejects PCMCIA CS lines.
