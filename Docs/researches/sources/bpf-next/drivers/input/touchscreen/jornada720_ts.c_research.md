# Research: sources/bpf-next/drivers/input/touchscreen/jornada720_ts.c

Source group: `group-002035-f7e73b7adfaf`
Grouped report: `Docs/researches/groups/group-002035-f7e73b7adfaf_research.md`

## `sources/bpf-next/drivers/input/touchscreen/jornada720_ts.c`
Purpose: simple IRQ-driven touchscreen driver for HP Jornada 7xx hardware using board-specific SSP transactions to fetch raw samples. Important symbols: `jornada720_ts_collect_data()` gathers three low-byte samples plus packed high bits, `jornada720_ts_average()` reconstructs and averages them, and `jornada720_ts_interrupt()` switches between pen-up GPIO state and sampled pen-down reporting. Dependencies/integration: tied to `mach/jornada720.h` helpers (`jornada_ssp_*`) and a `penup` GPIO converted to an IRQ; exports a host-bus input device with fixed calibrated X/Y ranges. Risks/study notes: entirely board-specific and not portable; only rising-edge IRQ is requested, so pen-up/pen-down semantics rely on the GPIO/controller behavior; no filtering beyond a 3-sample average, and SSP reply validation is just one `TXDUMMY` check.
