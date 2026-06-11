# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/missing-type-name-for-templates.cc

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/missing-type-name-for-templates.cc`
C++ template fixture declaring/defining `template_var1`, `template_var2`, and `template_var3`, then forward-declaring unnamed-parameter variants and instantiating them in `main`. The important configuration is the mix of template type/non-type parameters and forward declarations with omitted parameter names, which is exactly the sort of shape that can expose missing-type-name bugs in debug/type printers. Risk is compiler-dependent naming/mangling, but the source intentionally maximizes template metadata complexity.
