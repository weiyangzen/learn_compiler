# Research: sources/bpf-next/lib/dim/dim.c

Source group: `group-003968-70edf319f575`
Grouped report: `Docs/researches/groups/group-003968-70edf319f575_research.md`

## `sources/bpf-next/lib/dim/dim.c`
- Purpose: common DIM state-machine helpers and stat calculation.
- Important symbols: `dim_on_top`, `dim_turn`, `dim_park_on_top`, `dim_park_tired`, `dim_calc_stats`.
- Dependencies/configuration: depends on `<linux/dim.h>` types and macros like `BIT_GAP`, `DIM_NEVENTS`, and time helpers.
- Integration role: provides reusable movement/parking logic for profile tuning and computes normalized packet/byte/event/completion rates from two `dim_sample`s.
- Risks/study notes: `dim_calc_stats()` assumes 32-bit counter wrap handling via `BIT_GAP`; `delta_us == 0` makes stats invalid, so callers must tolerate skipped decisions.
