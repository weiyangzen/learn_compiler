# Research: sources/binutils-gdb/gdbsupport/poison.h

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/poison.h`
Purpose: compile-time poisoning of unsafe C memory/allocation APIs when used with non-trivial C++ types.

Key symbols: traits `IsMemsettable`, `IsRelocatable`, `IsMallocable`, `IsFreeable`; deleted overloads for `memset`, `memcpy`, `memmove`, `free`; wrapper templates/macros redefining `XNEW`, `XCNEW`, `XDELETE`, vector/variable/obstack variants.

Dependencies/integration: depends on `traits.h`, `obstack.h`, and preexisting `X*` allocation macros.

Risks/study notes: inclusion order matters because macros are redefined here; goal is guardrail, not runtime behavior; “mallocable” is stricter than ordinary heap-allocatable because it assumes trivial construction/destruction semantics.
