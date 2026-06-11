# Research: sources/binutils-gdb/gdb/solib-aix.h

Source group: `group-000354-74054285cfa8`
Grouped report: `Docs/researches/groups/group-000354-74054285cfa8_research.md`

## `sources/binutils-gdb/gdb/solib-aix.h`
- Purpose: public AIX solib declarations.
- Exposes `make_aix_solib_ops` and `solib_aix_get_toc_value`.
- Depends on `solib.h` types such as `solib_ops_up` and `program_space`.
- Integration role: used by AIX target/ABI setup and by code needing TOC lookup for a PC.
- Study note: the TOC helper being public signals that AIX relocation support is consumed outside the solib implementation itself.
