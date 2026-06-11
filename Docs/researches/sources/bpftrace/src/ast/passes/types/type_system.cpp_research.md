# Research: sources/bpftrace/src/ast/passes/types/type_system.cpp

Source group: `group-004691-b2c47bf976bb`
Grouped report: `Docs/researches/groups/group-004691-b2c47bf976bb_research.md`

## `sources/bpftrace/src/ast/passes/types/type_system.cpp`
- Purpose: builds external type metadata from kernel/module BTF and provides a debug dump pass.
- Important symbols: `CreateTypeSystemPass()`, `CreateDumpTypesPass()`.
- Dependencies: `FunctionInfo::kernel_info().load_btf("vmlinux")`, parsed BTF from `BitcodeModules`, `TypeMetadata`, `TypeMap`, `ast::Printer`.
- Integration role:
  - `TypeSystem` aggregates all visible BTF into one `TypeMetadata::global` namespace used later by the type resolver for extern/BTF functions.
  - `DumpTypes` prints discovered BTF functions/vars and the typed AST for debugging.
- Risks: BTF parse failures from imported modules are downgraded to warnings when the failure is just `ENODATA`; other parse errors surface. Merging multiple BTF sources can fail on append.
