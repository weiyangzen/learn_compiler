# Research: sources/binutils-gdb/gold/testsuite/odr_violation1.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/odr_violation1.cc`
Purpose: one side of an ODR-diagnostics scenario. It defines comparator class `Ordering` with one implementation, `SortAscending`, weak `OverriddenCFunction`, and `CreateOdrDerived1()` to instantiate `OdrDerived`; integration is to create one competing definition set. Study note: weak C symbol and class/vtable emission provide multiple ODR-relevant entities.
