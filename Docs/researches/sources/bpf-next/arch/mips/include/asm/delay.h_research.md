# Research: sources/bpf-next/arch/mips/include/asm/delay.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/delay.h`
- Purpose: exported delay-loop interfaces and safe `MAX_UDELAY_MS` bound.
- Important symbols/config: `__delay`, `__ndelay`, `__udelay`, macros `ndelay/udelay`, and HZ-derived `MAX_UDELAY_MS`.
- Dependencies/integration/risk: depends on `linux/param.h`; low-level implementation is elsewhere. The overflow comment is the main study note: callers should chunk larger microsecond delays.
