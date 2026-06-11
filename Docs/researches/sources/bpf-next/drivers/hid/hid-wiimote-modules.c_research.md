# Research: sources/bpf-next/drivers/hid/hid-wiimote-modules.c

Source group: `group-001868-b3919bb501b0`
Grouped report: `Docs/researches/groups/group-001868-b3919bb501b0_research.md`

## `sources/bpf-next/drivers/hid/hid-wiimote-modules.c`
- Purpose: Implements device-feature modules for wiimotes and extensions: keys, rumble, battery, LEDs, accelerometer, IR, Nunchuk, Classic Controller, Balance Board, Pro Controller, Drums, Guitar, Turntable, builtin/no Motion Plus, and Motion Plus itself.
- Important symbols: Each feature is a `struct wiimod_ops` with `probe/remove` and data handlers. Exported dispatch tables `wiimod_table[]`, `wiimod_ext_table[]`, and `wiimod_mp` are consumed by core. Module flags `WIIMOD_FLAG_INPUT`, `WIIMOD_FLAG_EXT8`, `WIIMOD_FLAG_EXT16` define input-device needs and minimum extension payload widths.
- Dependencies: Heavy use of input, LED, power-supply, workqueue, and sysfs APIs; depends on `wiiproto_req_*()` and shared `wiimote_data/state` fields from the header/core.
- Integration role: Translates protocol bytes into Linux subsystems. Core decides what to load; modules allocate/register input devices or other kernel interfaces and decode report fragments into key/axis/FF/battery/LED events.
- Risks: Many parsers are based on reverse-engineered bit layouts with Motion Plus and non-Motion Plus variants; small mistakes in flag state can corrupt decoding. Several open/close callbacks mutate `WIIPROTO_FLAG_EXT_USED`/`MP_USED` and force DRM reselection, so ordering bugs can affect data mode globally. The builtin/no-MP remove paths set flags instead of clearing them, which looks intentional only if unload never needs to restore prior state.
- Study notes: Best file for understanding user-visible capabilities. The per-extension comments document packet formats, calibration strategy, and where the implementation is heuristic rather than formally specified.
