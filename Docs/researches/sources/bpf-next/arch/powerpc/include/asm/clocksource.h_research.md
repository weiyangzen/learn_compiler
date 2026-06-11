# Research: sources/bpf-next/arch/powerpc/include/asm/clocksource.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/clocksource.h`
Purpose: thin wrapper re-exporting `asm/vdso/clocksource.h` as the powerpc clocksource include. No local logic.
Key symbols/config: dependency on VDSO clocksource definitions.
Integration/risk/study: Include-path convenience only.
