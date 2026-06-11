# Research: sources/bpf-next/drivers/input/serio/hil_mlc.c

Source group: `group-002030-a54bcca40d14`
Grouped report: `Docs/researches/groups/group-002030-a54bcca40d14_research.md`

## `sources/bpf-next/drivers/input/serio/hil_mlc.c`
Purpose: generic HP-HIL MLC core that owns device discovery, loop management, polling, and the serio-facing abstraction used by a lower transport driver.  
Important symbols/configuration: global `hil_mlcs` list plus `hil_mlcs_tasklet` and `hil_mlcs_kicker`; exported `hil_mlc_register()` / `hil_mlc_unregister()`; discovery helpers around `di_map`, `di_scratch`, `serio_map`; large table-driven state machine `hil_mlc_se[]` with nodes like `HILSEN_DISC`, `HILSEN_MATCH`, `HILSEN_OPERATE`, `HILSEN_DSR`.  
Dependencies/integration: depends on `linux/hil_mlc.h` types and on transport callbacks in each `hil_mlc` (`in`, `out`, `cts`); registers per-device `struct serio` ports and feeds upper serio drivers via `drv->interrupt()` and `serio_rescan()`.  
Risks/study notes: concurrency is split across rwlocks, semaphores, tasklet, and timer; packet assembly logic assumes sub-driver ISR correctly releases `isem`; many `BUG_ON()`s make malformed state fatal; the state table is the main study surface because control flow is encoded indirectly through `HILSEN_*` return conventions.
