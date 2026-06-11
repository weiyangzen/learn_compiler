# Research: sources/binutils-gdb/gdb/compile/compile-cplus-symbols.c

Source group: `group-000290-0007e1856059`
Grouped report: `Docs/researches/groups/group-000290-0007e1856059_research.md`

## `sources/binutils-gdb/gdb/compile/compile-cplus-symbols.c`
- Purpose: C++ analogue of C symbol conversion, with added scope-aware handling for namespaces/classes and broader symbol discovery.
- Important symbols: `gcc_cplus_convert_symbol` performs a three-stage search: local/full symbol lookup, linespec-style multi-symbol search, then minimal symbols; `gcc_cplus_symbol_address` resolves callable symbol addresses.
- Conversion behavior: `convert_one_symbol` mirrors the C loc-class handling but wraps non-local declarations in `compile_scope` push/pop so the plug-in sees the right namespace/class nesting; local computed/register/local vars still use `c_symbol_substitution_name`.
- C++ specifics: `compile_cplus_instance::decl_name` strips arguments/template details before passing names to the plug-in; namespace typedef symbols are skipped; minimal symbols are inserted under a pushed global namespace.
- Dependencies/integration: depends on `compile-cplus.h` scope machinery, `symbol_searcher`, `cp-support`, and shared local-variable substitution logic from `compile-c.h`.
- Risks/study notes: multiple symbol conversions can occur for one identifier; non-local declarations rely on scope inference from debug names; optimized-out/missing symbols surface as warnings/errors rather than silent omission.
