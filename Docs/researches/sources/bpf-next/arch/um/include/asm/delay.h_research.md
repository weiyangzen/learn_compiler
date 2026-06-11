# Research: sources/bpf-next/arch/um/include/asm/delay.h

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/delay.h`
- Purpose: overrides `ndelay()`/`udelay()` so UML time-travel modes can advance simulated time instead of burning host CPU.
- Important symbols: `um_ndelay()`, `um_udelay()`, macro redefinitions of `ndelay` and `udelay`.
- Dependencies/integration: depends on `time_travel_mode` and `time_travel_ndelay()`.
- Risks/study notes: busy-wait semantics change materially under `TT_MODE_INFCPU`/`TT_MODE_EXTERNAL`.
