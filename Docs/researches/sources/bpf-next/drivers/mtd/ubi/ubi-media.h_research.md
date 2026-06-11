# Research: sources/bpf-next/drivers/mtd/ubi/ubi-media.h

Source group: `group-002350-de5cace01113`
Grouped report: `Docs/researches/groups/group-002350-de5cace01113_research.md`

## `sources/bpf-next/drivers/mtd/ubi/ubi-media.h`
- Purpose: authoritative on-flash ABI for UBI metadata: EC headers, VID headers, volume table records, and fastmap structures.
- Important symbols/configuration: `UBI_VERSION`, `UBI_MAX_ERASECOUNTER`, header magic values, `UBI_VID_DYNAMIC/STATIC`, compatibility enums, `UBI_INTERNAL_VOL_START`, layout volume constants, `UBI_MAX_VOLUMES`, `UBI_VOL_NAME_MAX`, and all packed structs (`ubi_ec_hdr`, `ubi_vid_hdr`, `ubi_vtbl_record`, fastmap structs).
- Dependencies: included by `ubi.h` and used throughout metadata I/O, attach, WL, and volume-table logic. Endianness is explicit through `__be*` fields and conversion helpers in callers.
- Integration role: this file defines what must remain stable across boots and across implementations. All CRC coverage sizes (`*_SIZE_CRC`) are derived here and used by validation code in `io.c` and `vtbl.c`.
- Risks: comments document nuanced recovery semantics, especially `copy_flag`, `data_crc`, and `sqnum` interplay for duplicate LEB resolution. Packed layout means any field change is ABI-sensitive. There is a comment mentioning `%UBI_COMPAT_IGNORE`, but the enum in this file does not define that symbol; readers should trust the code, not legacy wording.
- Study notes: the layout volume is a normal internal dynamic volume with two duplicated LEBs; fastmap adds separate internal volume IDs and its own packed records, which `wl.c` and other fastmap-aware code must honor.
