# Research: sources/bpf-next/arch/arc/include/asm/delay.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/delay.h`
ARC delay-loop primitives. `__delay` uses `lp_count` hardware loops; `__udelay` converts microseconds via 64-bit multiply against `HZ * loops_per_jiffy`, and `udelay(n)` rejects compile-time constants above 20000 via `__bad_udelay`. Integration role is small busy waits. Risk: correctness depends on `loops_per_jiffy` calibration and integer scaling assumptions.
