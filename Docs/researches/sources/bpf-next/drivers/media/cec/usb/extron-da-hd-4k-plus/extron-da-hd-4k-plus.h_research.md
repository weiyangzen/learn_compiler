# Research: sources/bpf-next/drivers/media/cec/usb/extron-da-hd-4k-plus/extron-da-hd-4k-plus.h

Source group: `group-002100-51e890370f96`
Grouped report: `Docs/researches/groups/group-002100-51e890370f96_research.md`

## `sources/bpf-next/drivers/media/cec/usb/extron-da-hd-4k-plus/extron-da-hd-4k-plus.h`
- Purpose: private structs and constants for the Extron driver.
- Important symbols: `struct extron_port`, `struct extron`, `MAX_PORTS`, `MAX_EDID_BLOCKS`, `NUM_MSGS`, protocol buffers, per-port V4L2 controls, per-port RX queue/flags, splitter embedding.
- Integration role: central shared state between transport, CEC, EDID, V4L2, and splitter logic.
- Study notes: architecture is explicitly multi-port and multi-subsystem; `video_lock`, `serio_lock`, `edid_lock`, and per-port `msg_lock` divide responsibilities.
