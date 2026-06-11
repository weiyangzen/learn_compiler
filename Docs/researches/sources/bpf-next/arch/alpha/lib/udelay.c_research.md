# Research: sources/bpf-next/arch/alpha/lib/udelay.c

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/alpha/lib/udelay.c`
Implements Alpha busy-wait delays using `rpcc` and a precomputed `loops_per_jiffy`; `__delay` spins on a signed 32-bit cycle delta, while `udelay`/`ndelay` scale microseconds/nanoseconds into loop counts using `HZ` and per-CPU `LPJ` on SMP. Dependencies include scheduler CPU lookup, `asm/param.h`, `asm/smp.h`, and exported kernel delay APIs. Risk: comments explicitly limit intended use to very short delays, and arithmetic/truncation depends on 32-bit cycle-counter behavior.
