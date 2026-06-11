# Research: sources/bpf-next/drivers/media/cec/usb/extron-da-hd-4k-plus/cec-splitter.h

Source group: `group-002100-51e890370f96`
Grouped report: `Docs/researches/groups/group-002100-51e890370f96_research.md`

## `sources/bpf-next/drivers/media/cec/usb/extron-da-hd-4k-plus/cec-splitter.h`
- Purpose: data model and function prototypes for the generic splitter behavior layer.
- Important symbols: `struct cec_splitter_port`, `struct cec_splitter`, `STATE_CHANGE_MAX_REPEATS`, and the public splitter callback set.
- Integration role: bridges transport-specific per-port objects with generic CEC splitting logic.
- Study notes: per-output state tracks sink discovery, active-source status, pending request sequences/timestamps, power status, and latency.
