# Research: sources/bpf-next/include/linux/sched/loadavg.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/loadavg.h`
Purpose: classic load-average constants and helpers. It exposes the global `avenrun[]` data, fixed-point parameters, and load-decay formulas.
Key symbols: `FSHIFT`, `FIXED_1`, `LOAD_FREQ`, `EXP_{1,5,15}`, `calc_load()`, `calc_load_n()`, `LOAD_INT`, `LOAD_FRAC`, `calc_global_load()`.
Integration / risks / study notes: math is fixed-point and tuned to 5-second sampling; comments explain why precision choices matter. Any user-facing reporting should use the macros instead of assuming integer load values.
