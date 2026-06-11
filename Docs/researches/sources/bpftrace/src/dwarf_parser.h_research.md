# Research: sources/bpftrace/src/dwarf_parser.h

Source group: `group-004693-7f4c58ec77f1`
Grouped report: `Docs/researches/groups/group-004693-7f4c58ec77f1_research.md`

## `sources/bpftrace/src/dwarf_parser.h`
- Purpose: public DWARF parsing interface plus `DwarfParseError`; also defines a stub `Dwarf` API when libdw is unavailable.
- Important symbols: `Dwarf::GetFromBinary()`, `get_function_params()`, `resolve_args()`, `get_stype()`, `resolve_fields()`, `line_to_addr()`. `CuInfo` abstracts regular vs split CU DIE ownership/lifetime.
- Dependencies: `struct.h`, `types.h`, `util/result.h`, `std::filesystem`, and `elfutils/libdwfl.h` under `HAVE_LIBDW`.
- Integration role: presents a small, optional debug-info service boundary to the rest of bpftrace while hiding libdw session management and split-DWARF details.
- Risks: the no-libdw stub returns empty/default errors silently enough that callers must check for `nullptr`/failed `Result`; `debuginfo_path_cstr_` lifetime comment is important because DWFL dereferences lazily.
- Study notes: the header documents the subtle ownership rule for split CU DIEs and why `debuginfo_path_` must stay alive for the full DWFL session.
