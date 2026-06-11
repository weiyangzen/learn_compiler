# Research: sources/bpf-next/drivers/input/joystick/iforce/iforce-ff.c

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/iforce/iforce-ff.c`
- Purpose: force-feedback effect construction/upload logic for I-Force devices, including constant, periodic, and condition effects.
- Important symbols/config: modifier builders (`make_magnitude_modifier`, `make_period_modifier`, `make_envelope_modifier`, `make_condition_modifier`); change detectors (`need_*`); `make_core()` emits the common effect packet; public upload functions map Linux `ff_effect` structures to device memory/resources.
- Dependencies/integration: depends on `iforce_send_packet()`, core effect/resource bookkeeping in `struct iforce_core_effect`, and the input FF API types.
- Risks/study notes: manual scaling/packing is device-specific and nontrivial; comment in `make_condition_modifier()` explicitly warns about sign-extension assumptions on arithmetic right shift; `iforce_upload_condition()` only maps `FF_SPRING` and `FF_DAMPER` even though comments mention more condition-style effects.
