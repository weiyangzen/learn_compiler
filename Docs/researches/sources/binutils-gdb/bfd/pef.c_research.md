# Research: sources/binutils-gdb/bfd/pef.c

Source group: `group-000145-d5385b875897`
Grouped report: `Docs/researches/groups/group-000145-d5385b875897_research.md`

## `sources/binutils-gdb/bfd/pef.c`
- Purpose: BFD backend for classic Mac OS PEF/CFM binaries and PEF import libraries. It identifies the format, creates sections, sets architecture/start address, synthesizes symbols from traceback tables and import stubs, and registers `pef_vec` / `pef_xlib_vec`.
- Important symbols/configuration: `bfd_pef_parse_traceback_table`, `bfd_pef_parse_function_stub`, `bfd_pef_parse_symbols`, `bfd_pef_object_p`, `bfd_pef_xlib_object_p`; jump-table aliases map most unsupported operations to generic or no-op BFD handlers.
- Dependencies: uses `pef.h` structs, `pef-traceback.h` semantics, big-endian `bfd_getb*` readers, `bfd_make_section_anyway`, `_bfd_malloc_and_read`, and standard BFD target-vector machinery.
- Integration role: read-only object backend. It does not implement relocations or writing logic beyond generic stubs, but it exposes enough sections/symbols for inspection tools.
- Risks: several parser paths rely on hard-coded sizes and signatures; traceback parsing accepts only C/C++ tables; symbol synthesis depends on instruction-pattern matching for PowerPC stubs; visible header parsing is suspicious because `bfd_pef_read_header` reads the two 16-bit count fields with `bfd_getb32` at offsets 32/34 and truncates into `unsigned short`, which is worth verifying against the PEF spec. There is also a visible success-path leak in `bfd_pef_print_loader_section` where `loaderbuf` is not freed before return.
- Study notes: the file is mostly a reader plus symbol synthesizer. The most interesting logic is not section scanning but reconstructing names from traceback tables and imported symbol tables.
