# Research: sources/bpf-next/drivers/media/usb/pwc/pwc-timon.h

Source group: `group-002267-88f708c8bda1`
Grouped report: `Docs/researches/groups/group-002267-88f708c8bda1_research.md`

## `sources/bpf-next/drivers/media/usb/pwc/pwc-timon.h`
- Purpose: declarations for Timon mode/ROM tables.
- Important symbols: `PWC_FPS_MAX_TIMON`, `struct Timon_table_entry`, externs for `Timon_table`, `TimonRomTable`, `Timon_fps_vector`.
- Dependencies: `pwc.h`.
- Integration role: shared interface for codec2 mode selection and decompression setup.
- Study notes: `mode[13]` is one byte longer than Kiara’s command payload, matching the separate control logic in `pwc-ctrl.c`.
