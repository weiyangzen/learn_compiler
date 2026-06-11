# Research: sources/bpf-next/drivers/input/input-leds.c

Source group: `group-002015-be22be66f9c3`
Grouped report: `Docs/researches/groups/group-002015-be22be66f9c3_research.md`

## `sources/bpf-next/drivers/input/input-leds.c`
- Purpose: bridges `EV_LED` capabilities from input devices into LED class devices.
- Important symbols: `input_led_info[]` mapping LED codes to names/triggers, `struct input_led`, `struct input_leds`, brightness get/set callbacks, `input_leds_connect()/disconnect()`.
- Dependencies: LED class framework, input handler registration, optional VT and sound LED triggers via config macros.
- Integration role: registers an input handler matching `EV_LED`, opens the device, creates one LED class device per supported LED bit, and injects `EV_LED` events back when brightness is changed.
- Risks/study notes: handler `event()` is empty because LED state is read directly from device bitmaps; naming allocates per-LED strings with `kasprintf`; cleanup order matters because LED class devices hold references into the wrapper.
