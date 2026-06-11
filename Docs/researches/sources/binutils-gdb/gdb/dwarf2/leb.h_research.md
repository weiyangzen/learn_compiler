# Research: sources/binutils-gdb/gdb/dwarf2/leb.h

Source group: `group-000298-7fb4471b2dcb`
Grouped report: `Docs/researches/groups/group-000298-7fb4471b2dcb_research.md`

## `sources/binutils-gdb/gdb/dwarf2/leb.h`
- Purpose: inline byte/offset/string readers and declarations for out-of-line LEB and length helpers.
- Important symbols:
  - Inline fixed-width readers: `read_1_byte`, `read_2_bytes`, `read_3_bytes`, `read_4_bytes`, `read_8_bytes`, and signed variants.
  - `read_initial_length`, `read_offset`, `read_signed_leb128`, `read_unsigned_leb128`.
  - `read_n_bytes`: currently just returns the original buffer under `HOST_CHAR_BIT == 8`.
  - `read_direct_string`: returns inline C-string pointer or `NULL` for empty string, reporting consumed bytes.
- Dependencies: BFD accessors, host char width assumption, string APIs.
- Integration role: compact parsing interface used heavily in DWARF readers like line-header and line-program decoding.
- Risks:
  - `read_direct_string` maps empty strings to `NULL`, so callers must distinguish “empty string” from absent data intentionally.
  - The code assumes 8-bit host chars via `gdb_assert`; nonstandard hosts are unsupported here.
- Study notes: comments document historical DWARF draft behavior and old SGI format support, which explains some otherwise unusual APIs.
