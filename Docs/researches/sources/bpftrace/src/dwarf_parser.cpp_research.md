# Research: sources/bpftrace/src/dwarf_parser.cpp

Source group: `group-004693-7f4c58ec77f1`
Grouped report: `Docs/researches/groups/group-004693-7f4c58ec77f1_research.md`

## `sources/bpftrace/src/dwarf_parser.cpp`
- Purpose: libdw/libdwfl-backed DWARF adapter for type lookup, function signature extraction, CU/source matching, and source line to instruction address mapping.
- Important symbols: `Dwarf::GetFromBinary()` opens an offline DWFL session and rejects binaries with missing `debugaltlink`; `next_cu_info()` transparently upgrades skeleton CUs to split CUs when possible; `get_stype()` converts DWARF DIEs into `SizedType`; `resolve_fields()` populates `bpftrace_->structs`; `line_to_addr()` walks DWARF line tables.
- Dependencies: `elfutils` (`libdw`, `libdwfl`, `libdwelf`), `BPFtrace`, `Struct`/`SizedType`, `util::path_ends_with`, logging. Entire implementation is gated by `HAVE_LIBDW`.
- Integration role: bridges external debug info into bpftrace’s internal type system and argument-layout model, enabling typed function args, struct field resolution, and file:line probes.
- Risks: many DWARF helpers are assumed to succeed after attribute presence checks; malformed/missing DWARF is partly defended against (`get_die_name`, early `debugaltlink` check) but not uniformly. `find_type()` only searches `DW_TAG_structure_type`, so unions/enums/typedef-only lookups by name are not covered here.
- Study notes: array handling special-cases char arrays into strings; bitfield offset math differs for DWARF >=4 vs older encodings; split-DWARF warning path intentionally degrades instead of failing because skeleton CUs still carry minimal line/range info.
