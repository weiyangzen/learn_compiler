# Chunk Research: chunk_be8a6df0875d_0002

Source: `sources/llvm-project/flang/lib/Semantics/resolve-names.cpp`  
Line range: 6871-11073

## Scope

This chunk covers the latter half of Flang semantic name resolution. It starts inside `DeclarationVisitor` procedure declaration handling, then covers derived type binding finalization, DEC STRUCTURE handling, namelist/common/equivalence/save processing, derived type and component lookup helpers, construct scope/association resolution, execution-part skimmers, call/procedure resolution, module accessibility, specification-part orchestration, deferred initializer/binding checks, whole-program/module ordering, and the public `ResolveNames()` entry points.

## APIs and Entry Points

- `DeclarationVisitor::Pre/Post` handlers in this range cover procedure pointer initialization, procedure declarations, type-bound procedure parts/statements, final procedures, type-bound generics, DEC `STRUCTURE`, `UNION` TODO, structure fields, `ALLOCATE`, structure constructors, Cray based pointers, namelists, common blocks, equivalence, save statements, CUF kernel do constructs, and name/designator resolution helpers.
- Derived-type helpers include `ResolveDerivedType()`, `ResolveExtendsType()`, `NoteInterfaceName()`, `CheckExplicitInterface()`, `MakeTypeSymbol()`, `OkToAddComponent()`, and `GetParamValue()`.
- Initialization helpers include `Initialization()`, overloads of `PointerInitialization()`, `CheckRank()`, `CheckNonPointerInitialization()`, `NonPointerInitialization()`, and `LegacyDataInitialization()`.
- `ConstructVisitor` APIs resolve concurrent index names, locality specs, implied-DO scopes, DATA statement object marking, block/forall/do scopes, ASSOCIATE/CHANGE TEAM/SELECT TYPE/SELECT RANK association entities, construct names, and selector-derived type/attributes.
- `ExecutionPartSkimmerBase`, `ExecutionPartAsyncIOSkimmer`, and `ExecutionPartCallSkimmer` are local helper visitors used to skim execution subtrees for hidden names, async I/O implicit attributes, and procedure calls before normal execution resolution.
- `ResolveNamesVisitor` APIs in this range include call handling, import processing, specification-part walking, early declaration prepasses, generic/common/object symbol creation, final specification checks, statement-function analysis, pointer assignment/designator handling, compiler directive handling, program/program-unit traversal, scope-tree construction, deferred checks, execution-part resolution, and public `ResolveNames()` / `ResolveSpecificationParts()` entry points.
- `ModuleVisitor::Pre(AccessStmt)` and `SetAccess()` handle module `PUBLIC`/`PRIVATE` accessibility.

## Control Flow

- Procedure declaration flow records procedure interface names in `interfaceName_`, creates procedure entities with `DeclareProcEntity()`, applies `SAVE`, `EXTERNAL`, component-private defaults, CUDA data attributes, derived-type component registration, and possible specific-procedure tracking.
- Type-bound procedure flow is two phase. The first visit creates binding/generic symbols and stores generic binding-name pairs in `genericBindings_`; `Post(TypeBoundProcedurePart)` later resolves specifics against the type and parents, detects duplicate specifics, and populates `GenericDetails`. `DeferredCheckVisitor` later checks explicit interfaces and non-deferred binding legality.
- Specification statements use deferred queues in `specPartState_`: namelist groups are recorded then finished by `FinishNamelists()`, equivalence sets are stored then resolved in `CheckEquivalenceSets()`, and `SAVE` names/common blocks are accumulated then checked in `CheckSaveStmts()`.
- `Pre(SpecificationPart)` establishes a fresh `SpecificationPartState`, walks accelerator/OpenMP/directive/use/import/implicit/declaration sections in standard-sensitive order, performs prepasses for early dummy typing, generic creation, common blocks, and targets, then calls `FinishSpecificationPart()`.
- `ResolveSpecificationParts(ProgramTree&)` builds scopes top-down, adds child subprogram names, resolves each node's specification part, recursively processes child specifications, skims execution parts for procedure calls and async I/O attributes, closes the node scope, and applies implicit typing/CUDA/default-save postprocessing to symbols.
- `FinishSpecificationParts()` performs deferred pointer/non-parameter initializers, component default initializers, explicit interface checks, non-deferred type-bound binding checks, DATA designator resolution, and parameterized derived type instantiation finishing before execution parts are resolved.
- `ResolveExecutionParts()` re-enters each program-tree scope, walks execution parts, finishes namelists, reapplies module default accessibility for newly added names, pops the scope, and recurses into child nodes.
- `Pre(Program)` optionally topologically reorders module program units when a later module is used earlier in the same compilation unit; otherwise normal parse order is used. It diagnoses duplicate module definitions and module dependency cycles.
- The top-level `ResolveNames()` creates a per-run `ImplicitRulesMap`, stores it in `sharedImplicitRulesMap`, walks the program, and returns whether fatal errors occurred. The sibling-procedure `ResolveSpecificationParts(context, subprogram)` entry reuses or creates the shared implicit rules map and resolves only the referenced module procedure's specification parts.

## State

- `derivedTypeInfo_` tracks current derived-type/DEC STRUCTURE context: parent `EXTENDS`, default private components/bindings, whether `CONTAINS` was seen, sequence status, current type symbol, and DEC STRUCTURE mode.
- `interfaceName_` holds the active procedure interface name while visiting procedure declarations.
- `genericBindings_` maps type-bound generic symbols to unresolved specific binding names until the type-bound procedure part ends.
- `specPartState_` carries per-specification-part deferred state: namelist groups, equivalence sets, save info, common block object tracking, declare-target names, and forward references used by helpers outside this chunk.
- `checkIndexUseInOwnBounds_`, `deferImplicitTyping_`, `inSpecificationPart_`, and `inEquivalenceStmt_` alter name creation and diagnostics for implied-DO bounds, deferred initializer walks, specification expressions, and equivalence processing.
- `ConstructVisitor` maintains `associationStack_` and `currentAssociation_` for ASSOCIATE, CHANGE TEAM, SELECT TYPE, and SELECT RANK selector/name state.
- `ExecutionPartSkimmerBase` maintains a lightweight nested-scope stack of hidden local names, `IMPORT ONLY/NONE` filters, `USE` without `ONLY`, and block depth, independent of real semantic scopes.
- `ExecutionPartAsyncIOSkimmer` tracks `inAsyncIO_` and `asyncIONames_`; `ExecutionPartCallSkimmer` delegates procedure marking to a `ResolveNamesVisitor`.
- `sharedImplicitRulesMap` is a static pointer used to share implicit typing rules between the normal full-program resolver and on-demand module procedure specification resolution.

## Dependencies

- Parser node APIs from `parser::*` dominate traversal (`ProcDecl`, `TypeBoundProcedureStmt`, `SpecificationPart`, `ProgramTree`, `ProgramUnit`, `Designator`, etc.).
- Semantic model dependencies include `Scope`, `Symbol`, `Details` variants, `Attrs`, `DerivedTypeDetails`, `GenericDetails`, `ProcEntityDetails`, `ObjectEntityDetails`, `HostAssocDetails`, `NamelistDetails`, `CommonBlockDetails`, `AssocEntityDetails`, and `SubprogramDetails`.
- Expression/evaluation dependencies include `EvaluateExpr`, `AnalyzeExpr`, `FoldExpr`, `evaluate::DynamicType`, `evaluate::GetAttrs`, `evaluate::ExpressionAnalyzer`, `DataInitializations`, `AccumulateDataInitializations`, and `ConvertToInitializers`.
- Many correctness checks rely on helpers defined elsewhere in the file or other semantic units: `DeclareProcEntity`, `DeclareObjectEntity`, `ConvertToObjectEntity`, `ConvertToProcEntity`, `ApplyImplicitRules`, `MakeHostAssocSymbol`, `CheckUseError`, `CheckImports`, `CheckGenericProcedures`, `CheckPossibleBadForwardRef`, `SetPassNameOn`, `CanBeTypeBoundProc`, `FindInTypeOrParents`, `FindComponent`, `BeginSubprogram`, `EndSubprogram`, `BeginModule`, `BeginSubmodule`, and OpenACC/OpenMP resolution.
- Language feature and warning behavior depends on `SemanticsContext`, `LanguageFeature`, `UsageWarning`, target characteristics, CUDA builtins, PPC builtins, intrinsic procedure tables, and folding context.

## Risks and Edge Cases

- A lot of logic is deliberately deferred. Initializers, type-bound binding legality, equivalence sets, namelists, and DATA designators are not fully resolved when first seen, so incorrect ordering changes can produce wrong host association, bogus `IMPLICIT NONE` errors, or missed forward references.
- Procedure names can be accepted temporarily as derived types, associating entities, or object entities to recover from parse ambiguities such as structure constructors and array references. Later expression semantics must disambiguate them.
- `NameIsKnownOrIntrinsic()` may create symbols for unrestricted specific intrinsics, including inferred result types and PURE/ELEMENTAL attributes; this has side effects during what looks like a query.
- `ResolveName()` may create new implicit local or host-associated symbols, reject inaccessible host imports, convert dummies/common objects, note uplevel references, and emit implied-DO self-bound diagnostics. It is a high-risk central path.
- `ExecutionPartSkimmerBase` approximates nested scoping and hiding without full resolution. Its `USE` without `ONLY` behavior intentionally stops hiding analysis, so async I/O and call skimming are conservative.
- `ResolveSpecificationParts()` closes scopes before post-walk implicit typing and CUDA/device/default-save finalization. Later code must not assume every symbol is finalized before `EndScopeForNode()`.
- Module reordering in `Pre(Program)` only handles modules in the same compilation unit and reports cycles manually; non-module units are walked after reordered modules.
- `DeferredCheckVisitor` temporarily switches resolver scope into derived-type scopes while walking type definitions. Misbalanced scope restore would affect subsequent checks.
- Parameterized derived type instantiation finishing clones/folds pointer default initializer expressions under a PDT folding context; validation is intentionally postponed to declaration checking.
- Several TODOs remain visible: `UNION` support, some component-initializer constraint coverage, interface-block equivalence warning, BLOCK instantiation handling, and global compiler directives.

## Unresolved Cross-Chunk References

- The start of this chunk continues after code that sets and resets declaration attributes, CUDA data attributes, and `interfaceName_`; the earlier chunk defines many declaration visitor `Pre` handlers and helper implementations used here.
- `SpecificationPartState`, visitor class declarations, and many private helper declarations are above this chunk, including the exact shape of deferred state and the inheritance stack of `ResolveNamesVisitor`.
- `ProgramTree::Build`, `BeginScopeForNode()` collaborators, subprogram/module scope creation, use association collection, OpenACC/OpenMP visitors, and default access application are defined outside this chunk.
- Later semantic phases outside this file validate procedure compatibility, type-bound binding characteristics, DATA initialization/storage association, pointer target legality, and ambiguous function-reference/structure-constructor resolution.
- The report does not cover the earlier definitions of generic resolution helpers, implicit rules visitor behavior, import/use collection internals, CUDA/OpenACC symbol-copy details outside this range, or final semantic checking passes.
