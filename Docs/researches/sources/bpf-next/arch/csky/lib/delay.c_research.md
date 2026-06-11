# Research: sources/bpf-next/arch/csky/lib/delay.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/lib/delay.c`
Implements busy-loop delay primitives `__delay`, `__const_udelay`, `__udelay`, and `__ndelay`. It depends on `loops_per_jiffy` and `HZ`; integration is generic kernel timing helpers. Accuracy depends on calibration elsewhere.
