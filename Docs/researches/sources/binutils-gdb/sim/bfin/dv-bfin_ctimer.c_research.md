# Research: sources/binutils-gdb/sim/bfin/dv-bfin_ctimer.c

Source group: `group-000595-f25bb8eb84f5`
Grouped report: `Docs/researches/groups/group-000595-f25bb8eb84f5_research.md`

## `sources/binutils-gdb/sim/bfin/dv-bfin_ctimer.c`
Purpose: core timer peripheral model. It implements timer MMRs, schedules simulator events for expiry, maintains countdown state, and raises the timer interrupt port.

Important symbols/configuration: `struct bfin_ctimer`, enable/scale helpers, `bfin_ctimer_schedule/deschedule/update_count`, `bfin_ctimer_expire`, MMR read/write callbacks, and output port `IVG_IVTMR`.

Dependencies: device helpers, CEC interrupt numbering via `dv-bfin_cec.h`, and core timer bit definitions from `dv-bfin_ctimer.h`.

Integration role: simulates a CPU-local timer feeding the CEC interrupt path. Reads of `TCOUNT` are “live” by recomputing remaining ticks from the pending simulator event.

Risks: modeled timing is event-queue based and simplified; comments note uncertainty about writable `TPERIOD/TCOUNT` while enabled versus hardware behavior. `TINT` is treated as sticky but not W1C per observed behavior.

Study notes: the key design choice is lazy countdown maintenance through `hw_event_remain_time`, not decrementing every cycle.
