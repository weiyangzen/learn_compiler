# Research: sources/binutils-gdb/gdb/testsuite/lib/attributes.h

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/lib/attributes.h`
Purpose/config: portability shim for `__attribute__((noclone))`. Important symbols: include guard `ATTRIBUTES_H`, `ATTRIBUTE_NOCLONE`, `__has_attribute`, C/C++ linkage wrappers. Dependencies/role: lets tests use `ATTRIBUTE_NOCLONE` even on compilers without the attribute. Risks/study notes: intentionally expands to nothing when unsupported.
