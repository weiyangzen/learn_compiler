# Research: sources/bpf-next/arch/mips/bcm63xx/reset.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm63xx/reset.c`
Purpose: SoC-specific soft-reset bit mapping and exported core reset API. Important symbols: `bcm63xx_reset_bits` tables, `bcm63xx_core_set_reset()`, `bcm63xx_reset_bits_init()` choosing reset register per CPU. Dependencies: PERF soft-reset registers, CPU ID macros, spinlock. Integration: used by clock code and potentially drivers to pulse block resets. Risks/study notes: semantic is inverted at register level (`enable` clears bits in `__bcm63xx_core_set_reset`), so caller intent must match this API rather than raw register polarity.
