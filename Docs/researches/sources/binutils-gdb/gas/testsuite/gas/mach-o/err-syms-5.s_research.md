# Research: sources/binutils-gdb/gas/testsuite/gas/mach-o/err-syms-5.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mach-o/err-syms-5.s`
Darwin i386/PPC negative test for mismatched counts between `.indirect_symbol` entries and section payload size in stub/pointer sections. It mixes too-few, correct, and too-many cases using section types `symbol_stubs`, `lazy_symbol_pointers`, and `non_lazy_symbol_pointers`. Risk is ABI-accounting correctness; the expected diagnostics confirm GAS computes symbol counts from section size and entry width.
