# Research: sources/binutils-gdb/gnulib/import/warn-on-use.h

Source group: `group-000427-d99e967463ee`
Grouped report: `Docs/researches/groups/group-000427-d99e967463ee_research.md`

## `sources/binutils-gdb/gnulib/import/warn-on-use.h`
- Purpose: infrastructure for emitting compile-time warnings when nonportable/problematic functions are used.
- Important symbols/configuration: `_GL_WARN_ON_USE`, `_GL_WARN_ON_USE_ATTRIBUTE`, `_GL_WARN_ON_USE_CXX`, `_GL_WARN_EXTERN_C`; chooses GCC `__warning__` or Clang `__diagnose_if__` when available.
- Dependencies/integration: meant to be consumed by gnulib wrapper headers after a system declaration is already visible; supports special C++ overload-aware variant.
- Risks/study notes: poisoning only works safely when the target symbol’s signature is already known and unambiguous; if compilers lack attribute support, it degrades to no-op declarations rather than hard enforcement.
