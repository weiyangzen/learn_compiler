# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-icycle.S

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-icycle.S`
This Ada-oriented assembly models nested/inlined subprograms with both abstract and concrete instances, including a static link. Key symbols are `p__top`, `p__top__middle__inside.3062`, the abstract DIEs for `p__top__middle` and `p__top__middle__inside`, and `DW_TAG_inlined_subroutine` entries referring back via `DW_AT_abstract_origin`. It integrates as a regression for inline-cycle or nested-subprogram handling in Ada DWARF. Risk/study note: the structure is intentionally subtle, especially the reuse of `p__top__middle` as both abstract inline declaration and inlined subroutine instance.
