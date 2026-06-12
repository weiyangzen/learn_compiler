# Research: sources/gcc/gcc/m2/gm2-compiler/SymbolTable.def

## Purpose
`SymbolTable.def` is the central semantic database interface for the GNU Modula-2 front end. It defines symbol creation, scoping, type association, import/export bookkeeping, procedure signatures, constructor typing, liveness/quad metadata, packed/alignment flags, builtin tagging, and diagnostic support. Its breadth makes it the canonical contract between parser/semantic passes and GCC-facing code generation.

## Important APIs/Data Structures
- Core types: `ModeOfAddr`, `ProcedureKind`, `FamilyOperation`, plus `NulSym`.
- Scope/module lifecycle: `StartScope`, `EndScope`, `PseudoScope`, `GetCurrentScope`, `SetCurrentModule`, `SetFileModule`, `SetMainModule`, `GetCurrentModule`, `GetFileModule`, `GetMainModule`.
- Symbol constructors: `MakeModule`, `MakeDefImp`, `MakeInnerModule`, `MakeProcedure`, `MakeVar`, `MakeRecord`, `MakeEnumeration`, `MakeType`, `MakeHiddenType`, `MakeSet`, `MakeArray`, `MakePointer`, `MakeProcType`, `MakeImport`, `MakeImportStatement`, `MakeTemporary`, `MakeConstant`, `MakeConstString*`, `MakeSubrange`, `MakeUnbounded`, `MakeGnuAsm`, `MakeRegInterface`, `MakeError`.
- Type and signature APIs: `PutType`, `GetType`, `SkipType`, `GetDType`, `PutVar`, `PutConst`, `PutFunction`, `PutParam`, `PutVarParam`, `GetNthParam`, `NoOfParam`, `SetReturnOptional`, `UsesVarArgs`, `UsesOptArg`.
- Scope lookup and traversal: `GetSym`, `RequestSym`, `GetLocalSym`, `FromModuleGetSym`, `ForeachLocalSymDo`, `ForeachProcedureDo`, `ForeachModuleDo`, `ForeachImportedDo`, `ForeachExportedDo`.
- Import/export and hidden-type bookkeeping: `PutImported`, `PutExported`, `PutExportQualified`, `PutExportUnQualified`, `CheckForUnImplementedExports`, `ResolveImports`, `CheckHiddenTypeAreAddress`.
- Backend-facing metadata: `PutModuleFinallyFunction`, `GetModuleFinallyFunction`, `PutProcedureBuiltin`, `IsProcedureBuiltinAvailable`, `PutAlignment`, `GetAlignment`, read/write quad APIs, initialization-state APIs, `GetErrorScope`, `PutErrorScope`.

## Control Flow
Although declarative, the API surface reveals the compiler’s semantic progression:
1. Parsing creates modules, procedures, types, constants, and variables with `Make*` routines while `StartScope` and `EndScope` track visibility.
2. Early semantic passes fill symbol attributes such as types, parameter modes, declarations, export flags, and builtin mappings.
3. Mid-to-late passes resolve imports, constructor types, hidden-type legality, parameter heap variables, and packed equivalents.
4. Optimization/checking phases query quad ranges, initialization state, reachability, and solved-size/value flags.
5. GCC bridge code consumes backend-oriented attributes such as final `tree` attachments, procedure builtin availability, alignment, and module finally hooks.

## Dependencies
- Imports `SymbolKey.PerformOperation`, `NameKey.Name`, `gcctypes.tree`, `DynamicStrings.String`, `M2Error.ErrorScope`, and `Lists.List`.
- The comments reference `SymbolKey` trees, ALU stacks, quad tables, builtin availability, and pervasive/base scopes, showing that this module sits at the center of many front-end subsystems.

## Integration Points
- Parser and semantic passes rely on it for nearly every durable symbol identity or attribute.
- `SymbolConversion`, builtin handling, and GCC code emission depend on the backend-facing fields and queries.
- Diagnostics use declaration tokens, error scopes, unknown-symbol reporting, and import/export provenance.
- Dataflow/state analysis uses quad ranges and variable initialization metadata.

## Risks
- The interface is extremely wide, so conceptual cohesion is low and regression surface is high.
- Many APIs encode phase assumptions in comments rather than types, for example when a symbol must already be solved, hidden, imported, or declared.
- Numeric symbol IDs plus many specialized flags make stale or partially initialized state a realistic maintenance hazard.
- Some naming reflects long evolution (`Varient`, multiple declaration-token variants, optional-return-any helpers), which increases onboarding cost.

## Test/Build Signals
- This file is a major build contract: interface drift would break many compiler modules at compile time.
- Strong regression signals should include end-to-end tests for scoping, hidden types, imports/exports, packed types, unbounded arrays, builtin procedures, and initialization analysis.
- The heavy use of token-tracking and pass-specific comments indicates semantic tests are more valuable than isolated compilation-only checks.
