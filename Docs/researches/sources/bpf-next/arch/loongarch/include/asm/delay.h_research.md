# Research: sources/bpf-next/arch/loongarch/include/asm/delay.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/delay.h`
Declares arch delay backends and computes the safe `MAX_UDELAY_MS`. It exposes `__delay`, `__ndelay`, `__udelay`, simple macros `ndelay/udelay`, and bounds derived from `HZ`. This is standard timing glue; the key risk is overflow prevention driving the exported limit.
