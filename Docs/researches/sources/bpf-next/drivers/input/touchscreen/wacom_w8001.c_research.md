# Research: sources/bpf-next/drivers/input/touchscreen/wacom_w8001.c

Source group: `group-002037-3d93abffb902`
Grouped report: `Docs/researches/groups/group-002037-3d93abffb902_research.md`

## `sources/bpf-next/drivers/input/touchscreen/wacom_w8001.c`
- Purpose: serio driver for Wacom W8001 serial pen/touch devices, supporting pen, single-finger touch, and some two-finger touch models.
- Important symbols/config: packet lengths vary by device (`W8001_PKTLEN_*`); `w8001_interrupt()` multiplexes pen packets, touch packets, control/query responses, and 2-finger packets; `w8001_command()` sends serial commands and waits for `W8001_QUERY_PACKET`; `w8001_setup_pen()` and `w8001_setup_touch()` discover capabilities and configure one or two input devices.
- Dependencies: serio, input multitouch, completion/mutex synchronization.
- Integration role: probe opens serio, probes pen and touch capabilities independently, and may register separate pen and touch input devices sharing one backend object and one `open_count`.
- Risks/study notes: eraser vs side-button-2 is inferred heuristically from the same bit; touch coordinates may be scaled to pen ranges for consistency; command/response traffic is interleaved with normal interrupt parsing.
