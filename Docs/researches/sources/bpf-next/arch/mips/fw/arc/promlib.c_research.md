# Research: sources/bpf-next/arch/mips/fw/arc/promlib.c

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/fw/arc/promlib.c`
Purpose: PROM I/O helpers for ARC systems with board-cache handling and ARC32-on-64-bit support. Key symbols: `O32_STATIC`, `prom_putchar()`, `prom_getchar()`. Dependencies/integration: wraps `ArcWrite()`/`ArcRead()` with `bc_disable()/bc_enable()` and keeps static storage in CKSEG0/1 when 64-bit kernels call 32-bit firmware. Risks/study: file comments note ARC read/write may interfere with serial lines; static scratch storage is safe only because usage is effectively UP/serialized.
