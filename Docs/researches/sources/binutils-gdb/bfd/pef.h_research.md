# Research: sources/binutils-gdb/bfd/pef.h

Source group: `group-000145-d5385b875897`
Grouped report: `Docs/researches/groups/group-000145-d5385b875897_research.md`

## `sources/binutils-gdb/bfd/pef.h`
- Purpose: shared PEF type definitions and parser prototypes for `pef.c`.
- Important symbols/configuration: core headers (`bfd_pef_header`, `bfd_pef_loader_header`, `bfd_pef_xlib_header`), section descriptor `bfd_pef_section`, imported-library/symbol structs, magic tags (`BFD_PEF_TAG1`, `BFD_PEF_TAG2`, `BFD_PEF_XLIB_TAG1`, `BFD_PEF_VLIB_TAG2`, `BFD_PEF_BLIB_TAG2`), and section-kind enums.
- Dependencies: includes `bfd.h`; types like `asection *` and parser prototypes make this the ABI bridge between the generic BFD layer and PEF-specific reader code.
- Integration role: defines the in-memory representation stored in `abfd->tdata.pef_data` / `pef_xlib_data`.
- Risks: structure field widths imply intended on-disk sizes, so any mismatch in reader code is significant. `section_count` and `instantiated_section_count` are declared as 16-bit here, which makes the 32-bit reads in `pef.c` especially notable.
- Study notes: this header is thin and declarative; most semantics come from how `pef.c` populates and uses these structures.
