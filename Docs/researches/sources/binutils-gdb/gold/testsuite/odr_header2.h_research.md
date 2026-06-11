# Research: sources/binutils-gdb/gold/testsuite/odr_header2.h

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/odr_header2.h`
Purpose: base class declaration for ODR tests. It defines `OdrBase` with an inline virtual destructor; integration is to provide a polymorphic base whose vtable/typeinfo may surface in multiple objects. Risk/study: small but ABI-significant because virtual destructors create key RTTI artifacts.
