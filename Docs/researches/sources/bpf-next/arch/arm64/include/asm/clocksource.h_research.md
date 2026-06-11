# Research: sources/bpf-next/arch/arm64/include/asm/clocksource.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/clocksource.h`
Purpose: arm64 clocksource wrapper. Key symbols: sole include of `asm/vdso/clocksource.h`. Depends on VDSO clocksource definitions; integrates by re-exporting the arch clocksource API. Risks/study: no local behavior here.
