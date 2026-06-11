# Research: sources/binutils-gdb/gdb/dwarf2/unit-head.c

Source group: `group-000300-6fc1465fc754`
Grouped report: `Docs/researches/groups/group-000300-6fc1465fc754_research.md`

## `sources/binutils-gdb/gdb/dwarf2/unit-head.c`
- Purpose: parses and validates DWARF unit headers, including DWARF5 unit-type handling and type-unit signatures.
- Important symbols: `read_unit_head` parses length/version/unit type/abbrev offset/address size/signature/type offset; `read_and_check_unit_head` adds section-relative bookkeeping and basic bounds validation; `unit_head::read_address` decodes signed or unsigned addresses by `addr_size`.
- Dependencies: uses LEB/low-level byte readers, section metadata, stringify helpers for unit-type names, and DWARF error reporting.
- Integration role: first parsing stage before any DIE decoding; establishes the invariants later used by `cutu_reader` and unit caches.
- Risks: version/unit-kind combinations are strictly checked; malformed lengths or abbrev offsets hard-error. Section kind and unit type must match, except where DWARF5 permits more variants.
- Study notes: note the split between `m_length` in `unit_head` and `dwarf2_per_cu::m_length`; the latter explicitly includes the initial-length field.
