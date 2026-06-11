# Research: sources/binutils-gdb/gold/testsuite/gc_orphan_section_test.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/gc_orphan_section_test.cc`
Purpose: generates orphan sections to test GC reachability via linker-synthesized `__start_`/`__stop_` symbols. Important symbols are `__start__foo`, `foo` in section `_foo`, `boo` in `_boo`, and `main()` returning `*__start__foo`; integration is that `_foo` must be retained while `_boo` should be collectable. Risk/study: GNU section attributes and `__start__foo` behavior are ABI/linker conventions, so this is tightly coupled to ELF linker semantics.
