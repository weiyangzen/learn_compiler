# Research: sources/binutils-gdb/sim/bfin/dv-bfin_wdog.h

Source group: `group-000597-142fb4819ee4`
Grouped report: `Docs/researches/groups/group-000597-142fb4819ee4_research.md`

## `sources/binutils-gdb/sim/bfin/dv-bfin_wdog.h`
- Purpose: register bit definitions for the watchdog control register.
- Important symbols: `WDEV` mask and the four rollover destinations (`WDEV_RESET`, `WDEV_NMI`, `WDEV_GPI`, `WDEV_NONE`), plus `WDEN`, `WDDIS`, and latched rollover bit `WDRO`.
- Integration role: included by the watchdog model to interpret `ctl` contents and emit the correct port event.
- Risks: `WDEN`/`WDDIS` are encoded as magic values rather than single enable bits, so callers must preserve the hardware-style compare semantics used in `bfin_wdog_enabled()`.
- Study notes: this header is intentionally tiny; behavior lives entirely in `dv-bfin_wdog.c`.
