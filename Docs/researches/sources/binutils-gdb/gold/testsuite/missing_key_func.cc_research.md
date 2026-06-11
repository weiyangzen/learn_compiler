# Research: sources/binutils-gdb/gold/testsuite/missing_key_func.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/missing_key_func.cc`
Purpose: C++ test that leaves a class key function undefined to trigger a better linker diagnostic. Important symbols are class `C`, declared-but-undefined virtual `set()`, defined `clear()`, and `main()` instantiating `C`; integration is to force an undefined `vtable for C` reference. Study note: the missing key function is the semantic cause gold should mention.
