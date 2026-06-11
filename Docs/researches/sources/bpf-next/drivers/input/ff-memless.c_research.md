# Research: sources/bpf-next/drivers/input/ff-memless.c

Source group: `group-002015-be22be66f9c3`
Grouped report: `Docs/researches/groups/group-002015-be22be66f9c3_research.md`

## `sources/bpf-next/drivers/input/ff-memless.c`
- Purpose: force-feedback implementation for devices that cannot store effects in hardware, by combining active effects in software and replaying synthesized output.
- Important symbols: `struct ml_device`, `struct ml_effect_state`, timer-driven scheduler (`ml_schedule_timer`, `ml_effect_timer`), envelope math (`apply_envelope`, `calculate_next_time`), combiner (`ml_get_combo_effect`, `ml_combine_effects`), exported `input_ff_create_memless()`.
- Dependencies: built on `ff-core` objects/callbacks, `dev->event_lock`, kernel timer API, fixed-point trig helpers from `fixp-arith.h`.
- Integration role: installs FF callbacks (`upload`, `playback`, `set_gain`, `destroy`) on top of a normal `ff_device`; lets simple drivers provide only a `play_effect()` sink.
- Risks/study notes: heavy statefulness around `FF_EFFECT_STARTED/PLAYING/ABORTING`; timer rescheduling and state mutation happen under spinlock; combo logic groups by “compatible” effect type, so mixed-type behavior is constrained; review `ml_ff_playback()` plus `ml_play_effects()` first.
