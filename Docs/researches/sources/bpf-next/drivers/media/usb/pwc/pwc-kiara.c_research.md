# Research: sources/bpf-next/drivers/media/usb/pwc/pwc-kiara.c

Source group: `group-002267-88f708c8bda1`
Grouped report: `Docs/researches/groups/group-002267-88f708c8bda1_research.md`

## `sources/bpf-next/drivers/media/usb/pwc/pwc-kiara.c`
- Purpose: static mode tables and ROM decode tables for Kiara-family (codec3) webcams.
- Important symbols: `Kiara_fps_vector`, `Kiara_table[PSZ_MAX][6][4]`, and massive `KiaraRomTable[8][2][16][8]`.
- Dependencies: declarations from `pwc-kiara.h`.
- Integration role: `pwc-ctrl.c` uses `Kiara_table` to pick USB alternate settings and command payloads; `pwc-dec23.c` uses `KiaraRomTable` to build decompression lookup tables.
- Risks: these arrays are effectively firmware protocol data; corruption or mismatch would break mode programming or decompression with little type safety.
- Study notes: most entries are static data, not logic; understanding the driver often means tracing how these blobs are consumed rather than reading the table contents.
