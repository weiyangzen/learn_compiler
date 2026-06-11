# Research: sources/binutils-gdb/libiberty/cp-demangle.c

Source group: `group-000522-643f70d825b0`
Grouped report: `Docs/researches/groups/group-000522-643f70d825b0_research.md`

## `sources/binutils-gdb/libiberty/cp-demangle.c`
- **Purpose:** main GNU V3 / Itanium C++ ABI demangler implementation, including parsing mangled names into `demangle_component` trees and printing them back as human-readable C++/Java forms.
- **Important symbols/configuration:** public/core entrypoints `cplus_demangle_v3`, `cplus_demangle_v3_callback`, `java_demangle_v3`, `__cxa_demangle`, `__gcclibcxx_demangle_callback`, `cplus_demangle_mangled_name`, `cplus_demangle_type`, `cplus_demangle_print[_callback]`; large operator table `cplus_demangle_operators`; builtin type table `cplus_demangle_builtin_types`; mode macros `IN_LIBGCC2`, `IN_GLIBCPP_V3`, `STANDALONE_DEMANGLER`, `CP_DEMANGLE_DEBUG`, `CHECK_DEMANGLER`, `CP_DYNAMIC_ARRAYS`.
- **Dependencies:** uses `demangle.h` AST/type definitions, internal parser state from `cp-demangle.h`, libiberty helpers, libc allocation/string APIs, and optional `alloca`/VLA stack storage. Java formatting and standalone filter mode are compiled from the same file.
- **Integration role:** this is the implementation behind libiberty demangling and the C++ ABI runtime demangler. It also exposes AST-building helpers used by `cp-demint.c` and constructor/destructor classification helpers.
- **Risks:** very high parser/printer complexity, lots of recursive descent and stateful substitution handling. Stack usage can be large because component/substitution arrays are sized from mangled-name length and may live on stack via VLA/`alloca`; recursion limits and `MAX_RECURSION_COUNT` mitigate but do not eliminate fragility. Many legacy/extension paths coexist: old unresolved-name grammar, Java formatting, fold expressions, modules, lambdas, structured bindings, constraints, clone suffixes.
- **Study notes:** split understanding into four layers: `d_info` state and token helpers, tree constructors (`d_make_*`), grammar parsers (`d_*` functions like `d_name`, `d_expression`, `d_function_type`), then printers (`d_print_*`). The `expansion` counter is used as a size estimate, not as semantic state.
