# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-common-block.S

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-common-block.S`
Hand-written x86_64 assembly plus DWARF for a Fortran common-block case. Key symbols are `in_`, `MAIN__`, `main`, globals `foo_`/`fo_o_`, and the edited `DW_TAG_common_block`/`DW_TAG_variable` DIEs where `DW_AT_data_member_location` replaces plain `DW_AT_location` for selected members. It depends on GNU Fortran runtime entry points like `_gfortran_set_args`, `_gfortran_set_options`, and `_gfortran_abort`, and integrates as a precision regression for GDB’s handling of common blocks and member offsets. Main risks are the deliberately hand-hacked DIE sizes, `#if 0` alternates, and hard-coded offsets that make the file fragile but useful for studying exact DWARF encoding changes.
