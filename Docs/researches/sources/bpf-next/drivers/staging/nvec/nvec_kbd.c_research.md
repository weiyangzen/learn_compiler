# Research: sources/bpf-next/drivers/staging/nvec/nvec_kbd.c

Source group: `group-003342-c9f9c30c70ee`
Grouped report: `Docs/researches/groups/group-003342-c9f9c30c70ee_research.md`

## `sources/bpf-next/drivers/staging/nvec/nvec_kbd.c`
- Purpose: NVEC keyboard child driver, mapping EC keyboard events to Linux input and programming keyboard wake/LED state.
- Key symbols: `nvec_keys_notifier()`, `nvec_kbd_event()`, `nvec_kbd_toggle_led()`, `nvec_kbd_probe()/remove()`, global `keys_dev`.
- Dependencies/integration: registers a single `input_dev`, subscribes to NVEC notifier events, and sends keyboard commands via `nvec_write_sync/async`.
- Risks: uses one global device state (`keys_dev`), so the design assumes only one NVEC keyboard instance; Caps Lock LED handling explicitly works around a firmware bug by setting bits `0|1|2`.
- Study notes: probe pushes several initialization commands in sequence: enable keyboard, configure wake, enable wake key reporting, clear LEDs.
