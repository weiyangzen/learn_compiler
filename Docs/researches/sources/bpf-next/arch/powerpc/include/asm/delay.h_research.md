# Research: sources/bpf-next/arch/powerpc/include/asm/delay.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/delay.h`
Purpose: busy-wait delay API and a generic poll-with-timeout macro using the timebase. PPC64 also overrides `mdelay` to avoid shared-processor skew from loop-based generic code.
Key symbols/config: `__delay`, `udelay`, PPC64 `mdelay`, `spin_event_timeout()`, `tb_ticks_per_usec`, `mftb()`, `tb_ticks_since()`.
Integration/risk/study: `spin_event_timeout()` has two modes: active relax loop or delayed polling. The timeout semantics depend on timebase conversion being initialized correctly.
