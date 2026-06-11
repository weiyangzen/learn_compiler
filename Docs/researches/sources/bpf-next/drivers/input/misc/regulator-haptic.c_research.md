# Research: sources/bpf-next/drivers/input/misc/regulator-haptic.c

Source group: `group-002024-e0afc5f2fded`
Grouped report: `Docs/researches/groups/group-002024-e0afc5f2fded_research.md`

## `sources/bpf-next/drivers/input/misc/regulator-haptic.c`
Haptic driver that models rumble strength as regulator voltage between `min_volt` and `max_volt`, exposing `FF_RUMBLE`. Core elements are `struct regulator_haptic`, voltage computation in `regulator_haptic_set_voltage()`, on/off gating via `regulator_haptic_toggle()`, and memless FF callback `regulator_haptic_play_effect()`. It depends on regulator control, DT or platform data (`max-microvolt`, `min-microvolt`), workqueues, and PM hooks. Integration role is simple voltage-controlled haptics; key study point is the mixed locking model (`mutex`, workqueue, suspend/resume) and the implicit assumption that changing voltage can stand in for amplitude control.
