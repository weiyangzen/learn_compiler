# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-error.S

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-error.S`
This is gcc-generated x86_64 assembly for a trivial `main`, then hand-edited so the CU header advertises DWARF version `0x99`. Important symbols are `main`, standard `.cfi_*` directives, and otherwise normal `.debug_info`/`.debug_abbrev`/`.debug_aranges` sections. Integration role is a malformed-version regression ensuring GDB reports/handles unsupported DWARF sanely. Study note: because the rest of the DWARF is valid, any failure should isolate version validation, not general parsing.
