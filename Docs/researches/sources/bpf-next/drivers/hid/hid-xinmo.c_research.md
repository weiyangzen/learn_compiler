# Research: sources/bpf-next/drivers/hid/hid-xinmo.c

Source group: `group-001868-b3919bb501b0`
Grouped report: `Docs/researches/groups/group-001868-b3919bb501b0_research.md`

## `sources/bpf-next/drivers/hid/hid-xinmo.c`
- Purpose: Corrects out-of-range negative axis values from Xin-Mo arcade controllers so generic HID input code does not discard them.
- Important symbols: `xinmo_event()` intercepts `ABS_X/ABS_Y/ABS_Z/ABS_RX`; values below `-1` are clamped by injecting an `input_event(..., -1)` and returning `1` to stop normal processing.
- Dependencies: HID core input-event hook and product IDs from `hid-ids.h`.
- Integration role: Very narrow event quirk layer for devices whose descriptors advertise logical minimum `-1` but hardware reports `-2`.
- Risks: It only patches four axes and only the lower bound; if firmware emits other invalid values they still flow through. Manual `input_event()` injection depends on `field->hidinput->input` being valid during callback execution.
- Study notes: Useful illustration of when a driver chooses event-time correction instead of descriptor replacement.
