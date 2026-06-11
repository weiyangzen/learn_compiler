# Research: sources/binutils-gdb/gold/testsuite/odr_header1.h

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/odr_header1.h`
Purpose: part of ODR-violation test scaffolding. It includes `odr_header2.h` and defines `OdrDerived : OdrBase` with inline destructor; integration is to force vtable/type emission from multiple TUs. Study note: the header-only definition makes duplicate-but-compatible type emission likely.
