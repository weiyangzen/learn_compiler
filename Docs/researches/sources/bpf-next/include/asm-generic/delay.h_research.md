# Research: sources/bpf-next/include/asm-generic/delay.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/delay.h`
- Purpose: generic busy-wait delay API with constant-folded micro/nanosecond paths.
- Key symbols: `udelay()`, `ndelay()`, `UDELAY_CONST_MULT`, `NDELAY_CONST_MULT`, `DELAY_CONST_MAX`; extern architecture hooks `__udelay`, `__ndelay`, `__const_udelay`, `__delay`, plus `__bad_*delay`.
- Dependencies/integration: depends on `linux/math.h` and `vdso/time64.h` constants; common kernel timing primitive for atomic contexts.
- Risks/study notes: compile-time constants above `DELAY_CONST_MAX` intentionally fail; comments note that all busy-wait variants may return early under clock/cache variation.
