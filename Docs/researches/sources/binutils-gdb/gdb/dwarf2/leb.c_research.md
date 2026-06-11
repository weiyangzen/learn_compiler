# Research: sources/binutils-gdb/gdb/dwarf2/leb.c

Source group: `group-000298-7fb4471b2dcb`
Grouped report: `Docs/researches/groups/group-000298-7fb4471b2dcb_research.md`

## `sources/binutils-gdb/gdb/dwarf2/leb.c`
- Purpose: low-level DWARF scalar decoding helpers for LEB128, initial unit length, and variable-size offsets.
- Important symbols:
  - `read_unsigned_leb128`, `read_signed_leb128`: sequential decoders returning value plus bytes consumed.
  - `read_initial_length`: handles standard 32-bit, DWARF64 escape (`0xffffffff`), and optional IRIX nonstandard 64-bit length encoding.
  - `read_offset`: reads 4- or 8-byte offsets and throws `internal_error` on unsupported sizes.
- Dependencies: BFD byte readers and GDB error machinery.
- Integration role: foundational parsing utilities reused by line-table parsing and broader DWARF section readers.
- Risks:
  - No explicit overflow checking in LEB decoding loops; behavior relies on `ULONGEST` width and producer sanity.
  - `read_offset` is intentionally strict; any unexpected `offset_size` is treated as an internal bug.
- Study notes: the IRIX compatibility path is preserved behind `handle_nonstd`, showing GDB still carries legacy producer support here.
