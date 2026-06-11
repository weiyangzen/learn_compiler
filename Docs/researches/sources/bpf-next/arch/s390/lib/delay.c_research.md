# Research: sources/bpf-next/arch/s390/lib/delay.c

Source group: `group-000873-bb6fb12a00f1`
Grouped report: `Docs/researches/groups/group-000873-bb6fb12a00f1_research.md`

## `sources/bpf-next/arch/s390/lib/delay.c`
- Purpose: implements s390 delay primitives.
- Important symbols: `__delay()` is a simple branch-count loop; `delay_loop()` is TOD-clock based; exported `__udelay()` and `__ndelay()` convert units into TOD deltas.
- Dependencies: TOD clock helpers from `asm/timex.h`, `do_div`, and generic delay/export interfaces.
- Integration role: provides architecture hooks behind generic kernel busy-wait APIs.
- Risks: `__delay()` explicitly does not promise real time, only loop count. `__udelay()`/`__ndelay()` depend on TOD scaling constants (`<<12`, `<<9 / 125`), so portability is purely architectural.
- Study notes: s390 prefers TOD-clock polling for real delay functions, not pure calibrated loops.
