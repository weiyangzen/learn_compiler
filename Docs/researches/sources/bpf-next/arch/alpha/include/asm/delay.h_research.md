# Research: sources/bpf-next/arch/alpha/include/asm/delay.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/delay.h`
Purpose: declares busy-wait delay primitives. Key symbols: `__delay`, `udelay`, `ndelay`. Depends on out-of-line implementations; role is the arch contract used by generic timing code. Risks/study: no inline calibration detail is visible here.
