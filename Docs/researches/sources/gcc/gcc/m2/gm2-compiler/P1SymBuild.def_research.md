# Research: sources/gcc/gcc/m2/gm2-compiler/P1SymBuild.def

## Purpose
`P1SymBuild` defines the pass-1 symbol-building contract for modules, imports/exports, enumerations, hidden types, procedures, and import statements. This pass establishes a large part of the visible symbol skeleton used later.

## Important APIs/data structures
The interface is built around stack-discipline semantic actions. Major groups are module/scope lifecycle (`P1StartBuild*Module`, `P1EndBuild*Module`, `StartBuildInnerModule`, `EndBuildInnerModule`), import/export processing (`BuildImportOuterModule`, `BuildExportOuterModule`, `CheckExplicitExported`, `BuildImportInnerModule`, `BuildExportInnerModule`, `BuildImportStatement`, `AddImportToImportStatement`), type/procedure construction (`StartBuildEnumeration`, `EndBuildEnumeration`, `BuildHiddenType`, `StartBuildProcedure`, `EndBuildProcedure`, `BuildProcedureHeading`, `EndBuildForward`), and stack sentinels (`BuildNulName`, `BuildTypeEnd`).

## Control flow
The comments document a semantic-action pipeline driven directly by parser stack contents. Pass 1 starts and ends module scopes, wires import/export visibility, creates enumerations and hidden types, registers procedures and headings, and creates import-statement objects for current modules. Many procedures explicitly describe stack entry and exit states, making call order part of the public contract.

## Dependencies
There are no explicit imports, but the interface obviously depends on parser semantic stacks, name interning, module-universe lookup, scope management, and symbol-table mutation.

## Integration points
This module sits between `P1Build` and the shared symbol infrastructure. It also sets up import/export information that later passes, diagnostics, and code generation rely on.

## Risks
The major risk is stack-contract fragility. The comments show exact entry/exit layouts, so any parser action that pushes the wrong thing or calls the wrong builder will corrupt the symbol graph. Import/export rules are also semantically sensitive and easy to get subtly wrong.

## Test/build signals
The extensive stack documentation is itself a strong validation signal. Useful tests include definition vs implementation module handling, qualified/unqualified export behavior, hidden-type creation, and import-statement accumulation in nested modules.
