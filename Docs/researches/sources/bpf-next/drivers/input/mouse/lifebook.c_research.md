# Research: sources/bpf-next/drivers/input/mouse/lifebook.c

Source group: `group-002027-2b4e6041a859`
Grouped report: `Docs/researches/groups/group-002027-2b4e6041a859_research.md`

## `sources/bpf-next/drivers/input/mouse/lifebook.c`
Purpose: Fujitsu/Panasonic Lifebook touchscreen/touchpad PS/2 driver with DMI-gated detection, absolute mode enablement, optional secondary relative device, and support for both 3-byte and special 6-byte absolute packet formats. Important symbols are the DMI tables/callbacks, `lifebook_process_byte()`, `lifebook_absolute_mode()`, `lifebook_create_relative_device()`, and `lifebook_init()`. Dependencies are `psmouse`, `libps2`, input core, and DMI; integration includes a second input device (`dev2`) for relative packets while the main device reports absolute touch coordinates. Integration role: `psmouse-base.c` probes it early because detection is DMI-only and non-disruptive; init replaces default capabilities and sets `model` to 3 or 6 while leaving `pktsize` at 3 due to POLL behavior. Risks/study notes: protocol framing for 6-byte mode is unusual and partly validated by bit patterns, detection is platform-name driven rather than hardware-query driven, and the relative device is skipped for one DMI-limited serio path.
