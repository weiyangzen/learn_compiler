# Research: sources/bpf-next/arch/arm/lib/delay.c

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/delay.c`
Chooses between loop-based and timer-based delay implementations. Important symbols are exported `arm_delay_ops`, `register_current_timer_delay()`, `read_current_timer()`, `calibrate_delay_is_known()`, and `calibration_delay_done()`; the timer path computes resolution with `clocks_calc_mult_shift()` and rejects coarse timers (`>1000ns`). Integration role is arch delay calibration/plumbing; risk is registration order and duplicate timer providers, with the first sufficiently good timer winning unless calibration already finalized.
