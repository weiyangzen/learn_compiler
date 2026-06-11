# Research: sources/binutils-gdb/bfd/ihex.c

Source group: `group-000139-4e0d5ded2a42`
Grouped report: `Docs/researches/groups/group-000139-4e0d5ded2a42_research.md`

## `sources/binutils-gdb/bfd/ihex.c`
- Purpose: BFD backend for Intel HEX text files, supporting read, sectionization, and writeback.
- Important symbols/configuration: `ihex_scan` parses records line-by-line, validates hex digits/checksums, tracks `segbase` and `extbase`, creates one section per contiguous data span, and handles record types `0..5`; `ihex_set_section_contents` stores output fragments sorted by LMA; `ihex_write_object_contents` emits data records in `CHUNK`-sized pieces plus extended address/start records and EOF.
- Dependencies: `libiberty` hex helpers via `hex_init/hex_value/hex_p`, `safe-ctype.h`, BFD allocation/section APIs.
- Integration role: maps a textual ROM image format into BFD’s section abstraction and back, with architecture largely ignored.
- Risks: record-type handling is strict; malformed checksums or unsupported types hard-fail. Write path only supports 32-bit address space and contains subtle Intel-segment vs linear-address switching logic.
- Study notes: contiguous input records are coalesced into sections by VMA adjacency, but actual bytes are lazily loaded later by `ihex_read_section`.
