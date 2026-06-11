# Research: sources/bpf-next/drivers/input/mouse/sentelic.h

Source group: `group-002027-2b4e6041a859`
Grouped report: `Docs/researches/groups/group-002027-2b4e6041a859_research.md`

## `sources/bpf-next/drivers/input/mouse/sentelic.h`
Purpose: Sentelic register map, bit definitions, packet format constants, hardware version IDs, and private per-device state. Important symbols include `FSP_REG_*`, `FSP_BIT_*`, packet-type encodings, revision markers like `FSP_VER_STL3888_C0`, and `struct fsp_data` which caches versioning, button capabilities, flags, last register read, and multitouch state. Integration role: shared contract for `sentelic.c` and the PS/2 core via `fsp_detect()`/`fsp_init()`. Study note: the header makes the old/new hardware split explicit through revision constants and control-bit definitions.
