# Research: sources/binutils-gdb/gold/testsuite/icf_virtual_function_folding_test.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/icf_virtual_function_folding_test.cc`
Purpose: tests that virtual-call/vtable relocations remain correct when a virtual function folds with a free function in PIE. Important symbols are `fn2`, `Bar::fn1`, `Foo::fn1`, `get()`, and the virtual dispatch in `main`; integration is to ensure folded `Foo::fn1` still works through the vtable entry. Risk/study: it exercises dynamic relocation rewriting, not just ICF equivalence.
