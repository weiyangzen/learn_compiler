# Research: sources/binutils-gdb/binutils/budbg.h

Source group: `group-000155-77fd702be1c7`
Grouped report: `Docs/researches/groups/group-000155-77fd702be1c7_research.md`

## `sources/binutils-gdb/binutils/budbg.h`
- Purpose: interface header for generic debugging-info readers/printers and stabs/COFF debug translation helpers.
- Important symbols:
  - Generic debug API: `read_debugging_info`, `print_debugging_info`.
  - Stabs pipeline: `start_stab`, `finish_stab`, `parse_stab`, `write_stabs_in_sections_debugging_info`.
  - COFF hook: `parse_coff`.
- Dependencies:
  - Depends on BFD (`bfd`, `bfd_vma`, `bfd_byte`, `bfd_size_type`), symbol tables (`asymbol **`), and `FILE`.
  - `print_debugging_info` accepts a filename-remapping callback `char *(*)(struct bfd *, const char *, int)`.
- Integration role:
  - Pure contract layer between binutils tools and debugging-format backends; this header ties generic consumers to pluggable debug-format parsers/emitters.
- Risks:
  - Opaque `void *` handles make ownership/lifetime rules non-obvious from this file alone.
  - The callback-heavy interface suggests caller/backend coordination is critical; misuse would surface as runtime corruption rather than compile-time type errors.
- Study notes:
  - This header is small but important architecturally: binutils abstracts debug info as a generic intermediate representation, then formats like stabs/COFF plug into that pipeline.
