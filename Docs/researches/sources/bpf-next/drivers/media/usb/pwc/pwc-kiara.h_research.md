# Research: sources/bpf-next/drivers/media/usb/pwc/pwc-kiara.h

Source group: `group-002267-88f708c8bda1`
Grouped report: `Docs/researches/groups/group-002267-88f708c8bda1_research.md`

## `sources/bpf-next/drivers/media/usb/pwc/pwc-kiara.h`
- Purpose: declarations for Kiara mode/ROM tables.
- Important symbols: `PWC_FPS_MAX_KIARA`, `struct Kiara_table_entry`, externs for `Kiara_table`, `KiaraRomTable`, `Kiara_fps_vector`.
- Dependencies: `pwc.h`.
- Integration role: shared contract between control-mode selection and decompression code.
- Study notes: `mode[12]`, `alternate`, `packetsize`, and `bandlength` are the essential hardware-programming fields.
