# Research: sources/elfutils/backends/sparc_init.c

Source group: `group-004705-8274f628001c`
Grouped report: `Docs/researches/groups/group-004705-8274f628001c_research.md`

## `sources/elfutils/backends/sparc_init.c`
- Purpose: Registers all SPARC backend hooks into an `Ebl` instance.
- Key symbols: `sparc_init` installs relocation support from `common-reloc.c`, switches `core_note` to `sparc64_core_note` for ELFCLASS64, and hooks symbol/auxv/register/retval/object-attribute/CFI/register-init functions. It also sets `frame_nregs = 103` and `ra_offset = 8`.
- Dependencies/integration/risks: Central integration point for SPARC behavior across libebl/libdwfl. `RELOC_TYPE_ID(type) ((type) & 0xff)` is important because SPARC overloads high relocation bits with a secondary addend. Risk is broad coupling: mismatches between installed hooks and per-file register numbering would affect unwinding, core parsing, and relocation checks.
