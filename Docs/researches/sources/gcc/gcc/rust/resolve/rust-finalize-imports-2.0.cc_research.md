# Research: sources/gcc/gcc/rust/resolve/rust-finalize-imports-2.0.cc

## Purpose
This file implements `GlobbingVisitor`, the helper pass that materializes the contents of a glob import into the active `NameResolutionContext`.

## Important APIs/Data Structures
- `GlobbingVisitor::go(AST::GlobContainer*)`: dispatch entry point.
- Container-specific walkers: `visit_crate_container(...)`, `visit_module_container(...)`, and `visit_enum_container(...)`.
- Item visitors that call `ctx.insert_globbed(...)` for modules, macros, functions, statics, structs, tuple structs, enums, unions, and constants.

## Control Flow
`go(...)` switches on `GlobContainer::Kind` and iterates the appropriate item list. Each recognized item contributes one or more names to the resolver context, usually in the type or value namespace. Enum containers are handled specially by inserting variants directly, with struct-like variants omitted from the value namespace.

## Dependencies
The implementation depends on AST item/container types, `NameResolutionContext`, namespace definitions from `rust-rib.h`, `Analysis::Mappings` for glob-container metadata, and the default AST visitor base.

## Integration Points
`Early::finalize_glob_import(...)` calls this pass after a glob import target has been resolved. The inserted globbed definitions then participate in later path and identifier resolution through `NameResolutionContext`.

## Risks
Two obvious gaps remain: `visit(AST::ExternCrate&)` is intentionally empty and `visit(AST::UseDeclaration&)` has a `Handle cycles ?` comment, so recursive or chained glob behavior is unfinished. Namespace choices are encoded item-by-item here, making this file a likely source of semantic drift if AST categories change.

## Test/Build Signals
This pass is small, direct, and assertion-light, so regressions will likely surface as resolver behavior differences rather than local crashes. There are no local tests or defensive cycle checks.
