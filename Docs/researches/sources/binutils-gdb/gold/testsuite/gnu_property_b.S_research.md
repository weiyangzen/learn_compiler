# Research: sources/binutils-gdb/gold/testsuite/gnu_property_b.S

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/gnu_property_b.S`
Purpose: second GNU property note producer, this time with `GNU_PROPERTY_NO_COPY_ON_PROTECTED` and different x86 bitmasks. Integration role is to contribute conflicting/combinable properties so the linker must merge them. Risk/study: the test depends on exact linker merge policy for note payloads, not runtime behavior.
