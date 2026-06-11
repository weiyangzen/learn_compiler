# Research: sources/bpf-next/drivers/input/ff-core.c

Source group: `group-002015-be22be66f9c3`
Grouped report: `Docs/researches/groups/group-002015-be22be66f9c3_research.md`

## `sources/bpf-next/drivers/input/ff-core.c`
- Purpose: generic force-feedback core for upload/playback/erase/flush of `struct ff_effect` objects attached to an input device.
- Important symbols: `check_effect_access()`, `check_effects_compatible()`, `compat_effect()` for rumble-to-periodic emulation, exported APIs `input_ff_upload()`, `input_ff_erase()`, `input_ff_flush()`, `input_ff_event()`, `input_ff_create()`, `input_ff_destroy()`.
- Dependencies: `struct ff_device` callbacks (`upload`, `erase`, `playback`, `set_gain`, `set_autocenter`, `destroy`), device/event bitmaps, `dev->event_lock`, per-FF mutex.
- Integration role: called from evdev ioctls and input event dispatch; sets `dev->flush` and `dev->event` handlers for FF-capable devices and manages effect ownership per open file.
- Risks/study notes: ownership is enforced by `file *`; compatible replacement is type-restricted, especially for `FF_PERIODIC`; erase path temporarily clears owner before device callback, then restores on failure; good entry points are `input_ff_create()` and `input_ff_event()`.
