# Research: sources/binutils-gdb/gold/testsuite/odr_violation2.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/odr_violation2.cc`
Purpose: other side of the ODR scenario with intentionally different definitions. It changes `Ordering::operator()`, provides strong `OverriddenCFunction`, defines `SometimesInlineFunction`, and instantiates `CreateOdrDerived2()`; integration is to trigger gold’s ODR-violation detection/reporting based on debug/type info and symbol bodies. Risk/study: comments show line-number shaping is intentional for stable diagnostics.
