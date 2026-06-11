# Research: sources/bpf-next/arch/xtensa/include/asm/delay.h

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/delay.h`
Purpose: busy-wait delay implementation based on `ccount`.
Key pieces: `__delay`, `udelay`, `ndelay`, compile-time maximum guards, and cycle conversion using `ccount_freq`.
Integration/risk/study: `__delay` uses hand-coded loop timing assumptions; `udelay`/`ndelay` depend on accurate `ccount_freq`.
