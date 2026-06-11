# Research: sources/binutils-gdb/include/gcc-cp-fe.def

Source group: `group-000482-122a132eb353`
Grouped report: `Docs/researches/groups/group-000482-122a132eb353_research.md`

## `sources/binutils-gdb/include/gcc-cp-fe.def`
Purpose: large macro-driven method catalog for the C++ libcc1 front-end. Important content groups: scope manipulation (`push_namespace/class/function`, `reactivate_decl`, using/alias/friend support), declaration and special-member modeling, template parameters/specializations/dependent names, expression builders for unary/binary/cast/new/call/lambda operations, class/enum construction, method/ref/pointer-to-member type creation, and builtin scalar/nullptr/error/static_assert helpers. Integration role: this file is the semantic surface area of C++ expression compilation between GDB and GCC; it is included into a vtable, so order is ABI. Risks/study notes: comments encode many hidden invariants, especially around reentering scopes, template dependence, and constructor/destructor clone naming; implementation must follow them precisely.
