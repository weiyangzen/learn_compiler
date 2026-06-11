# Research: sources/bpf-next/lib/xz/xz_crc32.c

Source group: `group-003988-7d48385165d9`
Grouped report: `Docs/researches/groups/group-003988-7d48385165d9_research.md`

## `sources/bpf-next/lib/xz/xz_crc32.c`
- Purpose: compact internal CRC32 implementation for IEEE-802.3 polynomial, used when the XZ code needs its own CRC path.
- Important symbols: `xz_crc32_table[256]`, `xz_crc32_init()`, `xz_crc32()`.
- Dependencies/config: only includes `xz_private.h`. `STATIC_RW_DATA` is overridden for some pre-boot environments, so the table placement/storage class is environment-sensitive.
- Integration role: provides table-driven CRC for stream/header/index/check validation where internal CRC is configured.
- Risks: table must be initialized before use; the file itself does not force init ordering. Performance is intentionally smaller/slower than larger-table implementations.
- Study notes: the polynomial setup and byte-at-a-time update logic are straightforward; the interesting detail is pre-boot compatibility via `STATIC_RW_DATA`.
