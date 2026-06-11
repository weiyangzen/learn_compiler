# Research: sources/bpf-next/sound/usb/caiaq/control.c

Source group: `group-004403-c68c11c4f780`
Grouped report: `Docs/researches/groups/group-004403-c68c11c4f780_research.md`

## `sources/bpf-next/sound/usb/caiaq/control.c`
- Purpose: exposes device-specific LED/IO controls as ALSA controls for many Native Instruments products.
- Important symbols: generic handlers `control_info/get/put`; `CNT_INTVAL` marks byte-valued controls vs packed boolean bits; large controller descriptor tables (`*_controller[]`) map human-readable control names to indices; `add_controls()` instantiates controls from the chosen table.
- Dependencies/config: depends on EP1 command helpers in `device.c`, product IDs from `device.h`, and ALSA control APIs.
- Integration role: optional user-facing hardware control layer added after card registration.
- Risks: `control_put()` mutates `control_state` optimistically and rolls back on send failure, but concurrent updates are not locked; product-specific command path branching is extensive and easy to desynchronize from firmware expectations.
- Study notes: some devices use `EP1_CMD_DIMM_LEDS`, some `WRITE_IO`, and Traktor Kontrol S4 bypasses EP1 entirely for intensity writes via bulk EP8.
