# Research: sources/bpf-next/drivers/input/joystick/maplecontrol.c

Source group: `group-002016-a400699b73d2`
Grouped report: `Docs/researches/groups/group-002016-a400699b73d2_research.md`

## `sources/bpf-next/drivers/input/joystick/maplecontrol.c`
- Purpose: Dreamcast Maple bus controller driver exposing controller buttons, hats, triggers, and analog sticks.
- Important symbols/config: `dc_pad_callback()` decodes the Maple reply payload from `recvbuf`; `probe_maple_controller()` inspects `function_data[0]` bitfields to decide which keys/axes to expose.
- Dependencies/integration: Maple bus APIs (`maple_getcond_callback`, `maple_driver_register`), one input device per Maple controller function, device-private `struct dc_pad`.
- Risks/study notes: callback decodes fixed byte offsets in the Maple response buffer; open/close only arm or disarm periodic Maple polling, so reporting cadence is bus-driven rather than input-poll-driven.
