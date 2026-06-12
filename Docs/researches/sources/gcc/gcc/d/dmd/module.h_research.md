# Research: sources/gcc/gcc/d/dmd/module.h

## Purpose
Defines package/module ownership and the central per-module state container used by parsing, semantic scheduling, import tracking, documentation/macros, coverage, and backend bookkeeping.

## Important APIs/data structures
`Package` extends `ScopeDsymbol` with package classification (`PKG`), ancestry queries, and package-module association. `Module` extends `Package` and adds global registries (`rootModule`, `modules`, `amodules`, `deferred*`), source/output filenames, source bytes, import lists, version/debug identifiers, search caches, documentation macros, coverage fields, and factory/loading methods such as `create`, `load`, `read`, and `parse`. `ModuleDeclaration` captures parsed `module` syntax.

## Control flow
A module is created or loaded, source bytes are read, parsing populates declarations and `ModuleDeclaration`, semantic passes use deferred lists and import arrays, and backend/doc/codegen phases read coverage, file outputs, and macro tables. `imports`, `selfImports`, and `rootImports` encode import-graph queries that later phases consult.

## Dependencies
Depends on `dsymbol.h` and forward declarations for parser/file-buffer helper structs. File paths use `FileName` from `globals.h` transitively through included types.

## Integration points
This is the main join point for imports, scope ownership, JSON/header generation, codegen, and diagnostics. `imports.cc` builds debug/import declarations from `Module`. `expr.cc` uses `Module` transitively via declarations and nested function/module ownership.

## Risks
`Module` accumulates parser, semantic, documentation, and backend state in one mutable object, so lifecycle mistakes are easy. The static registries and deferred semantic lists create hidden global ordering dependencies. Search caching fields also imply reentrancy hazards.

## Test/build signals
Signals include successful source loading/parsing, correct import graph behavior, coverage collection, and artifact path computation for object, header, docs, JSON, and dependency outputs.
