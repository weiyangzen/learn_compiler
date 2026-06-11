# Research: sources/elfutils/libdwfl/image-header.c

Source group: `group-004713-abaacb9cd237`
Grouped report: `Docs/researches/groups/group-004713-abaacb9cd237_research.md`

## `sources/elfutils/libdwfl/image-header.c`
- Purpose: detect and skip a Linux kernel boot/image wrapper header so libdwfl can open the embedded payload ELF/compressed image.
- Important symbols/config: `__libdw_image_header`, `MAGIC1`, `MAGIC2`, `MIN_VERSION`, header offsets like `H_PAYLOAD_OFFSET` and `H_PAYLOAD_LENGTH`.
- Dependencies: byte-order helpers/macros, `pread_retry`, libdwfl error codes.
- Integration role: fallback path in `open.c` when the file is not directly ELF or compressed; adjusts `*start_offset` to the embedded payload.
- Risks/study notes: only understands the specific Linux x86 boot header layout documented in kernel sources; requires enough mapped/readable bytes; validates payload bounds conservatively before accepting.
