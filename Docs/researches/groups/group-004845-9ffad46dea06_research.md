## `sources/llvm-project/clang/lib/Analysis/CalledOnceCheck.cpp`
- Purpose: intra-procedural CFG-based analysis that enforces “called once” contracts on callback-like parameters and captured parameters, reporting never-called and double-call violations through `CalledOnceCheckHandler`.
- Important symbols: `ParameterStatus` encodes lattice-like states (`NoReturn`, `Escaped`, `DefinitelyCalled`, `NotCalled`, `MaybeCalled`, `Reported`, `NotVisited`); `State` stores per-tracked-parameter status per CFG block; `DeclRefFinder`, `NamesCollector`, and `NotCalledClarifier` are AST/diagnostic helpers; `CalledOnceChecker` runs the backward dataflow.
- Configuration and heuristics: tracks explicitly annotated `CalledOnceAttr` params plus optional convention-based candidates (`completionHandler`, `reply`, selector suffixes, `swift_async`, known GCD APIs in `KNOWN_CALLED_ONCE_PARAMETERS`); `SuppressOnConventionalErrorPaths` exists but is currently disabled.
- Dependencies and integration: depends on `AnalysisDeclContext`, `CFG`, `BackwardDataflowWorklist`, AST parent maps/visitors, Objective-C AST nodes, builtin inspection, and handler callbacks such as `handleDoubleCall`, `handleNeverCalled`, and block-guarantee reporting.
- Risks: deliberately lenient escape modeling can suppress real issues; block-call-site inference is shallow; cleanup attributes disable some path-completeness conclusions; conventional-name heuristics are high-value but inherently noisy; backward merging relies on carefully chosen bitmask semantics.
- Study notes: the central design choice is backward propagation from `EXIT`, which improves diagnostics for missing-call paths; the most important reading path is `check()` -> `joinSuccessors()` -> statement visitors -> `checkEntry()`.

## `sources/llvm-project/clang/lib/Analysis/CloneDetection.cpp`
- Purpose: implements AST-based clone detection for statement sequences, especially Type II clones that ignore identifiers/literals while preserving structure.
- Important symbols: `StmtSequence` abstracts either a single statement or a `CompoundStmt` slice; `saveHash()` recursively hashes statements and all subsequences; `CloneTypeIIStmtDataCollector` gathers structural data; `RecursiveCloneTypeIIHashConstraint` groups by hash; `RecursiveCloneTypeIIVerifyConstraint` removes hash collisions via full structural comparison; `VariablePattern` models variable-use patterns for suspicious-clone refinement.
- Dependencies and integration: uses `StmtVisitor`, `clang/AST/DataCollection.h`, `SourceManager`, `llvm::MD5`, `FoldingSetNodeID`, and clone-constraint interfaces from `CloneDetection.h`.
- Behavioral details: `OnlyLargestCloneConstraint` drops groups contained in larger groups; `FilenamePatternConstraint` filters likely generated files by filename regex; `MinComplexityConstraint` discounts same-macro expansions so macro-generated code does not dominate complexity.
- Risks: subsequence generation in `saveHash()` is combinatorial within large `CompoundStmt`s; `OnlyLargestCloneConstraint` is explicitly quadratic over groups; variable-pattern comparison assumes equal occurrence counts and only reports the first mismatch detail.
- Study notes: the pipeline is hash first, verify second, then optional semantic constraints; the most important correctness boundary is “same collected structural data” rather than textual equality.

## `sources/llvm-project/clang/lib/Analysis/CocoaConventions.cpp`
- Purpose: implements Cocoa/CoreFoundation naming/type heuristics used by analyses that reason about ownership and reference-counted object conventions.
- Important symbols: `cocoa::isRefType()` recognizes CF-style opaque pointer typedef stacks ending in `Ref`; `coreFoundation::isCFObjectRef()` extends that to CF/CG/CM/DiskArbitration families; `cocoa::isCocoaObjectRef()` recognizes Objective-C object pointer types and NSObject-derived interfaces; `coreFoundation::followsCreateRule()` scans function names for `Create`/`Copy` ownership conventions.
- Dependencies and integration: depends on AST `QualType`, Objective-C decls, identifier access, and `CharInfo` helpers; consumed by higher-level ownership/retain-release analyses, not implemented here.
- Behavioral details: typedef-unwrapping explicitly rejects `xpc_` names even if they look CF-like; forward-declared Objective-C interfaces are assumed NSObject-like; create-rule matching is lexical and case-sensitive in ways designed to avoid matching substrings inside other words.
- Risks: heuristics are intentionally convention-based, so framework-specific edge cases can slip through; `isRefType()` assumes a `void *` style underlying representation; `followsCreateRule()` ignores annotations or semantics beyond the name.
- Study notes: this file is small but foundational; most value comes from understanding what ownership analyses treat as “object-like” without requiring full semantic modeling.

## `sources/llvm-project/clang/lib/Analysis/CodeInjector.cpp`
- Purpose: trivial out-of-line definition unit for `CodeInjector`.
- Important symbols: only empty constructor and destructor definitions for `CodeInjector`.
- Dependencies and integration: includes `clang/Analysis/CodeInjector.h`; likely exists to provide a key function / vtable emission point or stable linkage for the interface.
- Risks: no local logic; any behavior is entirely in the header or subclasses.
- Study notes: low research value by itself; relevant only as a linkage anchor.

## `sources/llvm-project/clang/lib/Analysis/ConstructionContext.cpp`
- Purpose: builds normalized `ConstructionContext` objects from CFG-emitted “layers” describing how C++ objects are constructed, materialized, elided, returned, captured, or initialized.
- Important symbols: `ConstructionContextLayer::create()` allocates layers in `BumpVectorContext`; `isStrictlyMoreSpecificThan()` compares layer chains; `ConstructionContext::createFromLayers()`, `createBoundTemporaryFromLayers()`, and `createMaterializedTemporaryFromLayers()` validate layer shapes and instantiate specific subclasses such as `SimpleTemporaryObjectConstructionContext`, `ElidedTemporaryObjectConstructionContext`, `ArgumentConstructionContext`, and C++17 elision contexts.
- Dependencies and integration: depends on AST nodes like `MaterializeTemporaryExpr`, `CXXBindTemporaryExpr`, `DeclStmt`, `ReturnStmt`, `LambdaExpr`, `CXXCtorInitializer`, Objective-C message expressions, and the CFG’s layer production contract.
- Behavioral details: handles pre-C++17 elidable constructors via `ElidableConstructorKind`; treats lifetime-extended temporaries specially by dropping temporary destructor tracking; many impossible combinations are guarded with `llvm_unreachable`.
- Risks: correctness depends tightly on CFG layer sequencing invariants; failed construction-context creation can degrade modeling, especially around elision; many branches assume non-trivial destructors or exact AST forms.
- Study notes: this file is best read as a decoder from CFG metadata to semantic construction categories; understanding the `ConstructionContextItem::Kind` switch cases is the key.

## `sources/llvm-project/clang/lib/Analysis/Consumed.cpp`
- Purpose: intra-procedural typestate analysis for “consumable” objects, tracking states like `unconsumed`, `consumed`, and `unknown` across CFG paths and emitting diagnostics for misuse.
- Important symbols: numerous attribute mappers (`ConsumableAttr`, `CallableWhenAttr`, `ParamTypestateAttr`, `ReturnTypestateAttr`, `SetTypestateAttr`, `TestTypestateAttr`); `PropagationInfo` carries transient expression/test facts; `ConsumedStmtVisitor` propagates typestate through expressions and calls; `ConsumedStateMap` stores variable and temporary states; `ConsumedBlockInfo` manages per-block state joining and loop handling; `ConsumedAnalyzer::run()` drives the CFG traversal.
- Dependencies and integration: depends on `AnalysisDeclContext`, `CFG`, `PostOrderCFGView`, AST visitors, destructor CFG elements, and a `ConsumedWarningsHandlerBase` sink for all warnings.
- Behavioral details: method/function calls both validate preconditions and mutate caller-side states; boolean tests can split states across branches; loop backedges intersect states and warn on mismatches; temporaries are tracked separately from named vars.
- Risks: file comments list many deferred limitations, including incomplete loop/boolean precision and limited diagnostics; intersections often collapse to `CS_Unknown`, reducing precision; analysis is intra-procedural and annotation-driven.
- Study notes: the core mental model is typestate over CFG joins plus attribute semantics on APIs; the main execution path is `run()` -> `ConsumedStmtVisitor` per block -> `splitState()` for conditional refinement.

## `sources/llvm-project/clang/lib/Analysis/Dominators.cpp`
- Purpose: provides out-of-line anchor definitions for `CFGDominatorTreeImpl<true>` and `<false>`.
- Important symbols: template specializations of `anchor()` for post-dominator and dominator trees.
- Dependencies and integration: includes `clang/Analysis/Analyses/Dominators.h`; this is a linkage/RTTI anchor file rather than algorithmic implementation.
- Risks: no local logic.
- Study notes: useful only to know where vtable emission for these templates is forced.

## `sources/llvm-project/clang/lib/Analysis/ExprMutationAnalyzer.cpp`
- Purpose: AST-matcher-based analysis that detects whether an expression, declaration, or pointee is potentially mutated anywhere within a statement subtree or function body.
- Important symbols: `canExprResolveTo()` and `ExprPointeeResolve` normalize aliasing-like AST patterns; many custom AST matchers capture conservative relationships; `ExprMutationAnalyzer::Analyzer` exposes `findMutation()` / `findPointeeMutation()` and memoizes results; mutation finders cover direct assignment/inc-dec, member mutation, array element mutation, casts, range-fors, references, non-const function args, and pointee escapes; `FunctionParmMutationAnalyzer` recurses into templated function bodies for forwarding-reference cases.
- Dependencies and integration: heavily depends on `ASTMatchers`, `Stmt`/`Expr` hierarchy, and `ASTContext`; intended for diagnostics/refactorings that need a cheap mutation query rather than full alias analysis.
- Behavioral details: treats taking an address, non-const ref binding, unresolved dependent calls, move-only smart-pointer dereference/arrow, and some dependent-type operations conservatively as mutation; skips unevaluated contexts via `isUnevaluated()`.
- Risks: intentionally conservative, so false positives are expected; recursive cross-function parameter analysis is memoized to avoid infinite recursion but still only follows specific patterns; dependent-type cases are often classified as mutating because resolution is unavailable pre-instantiation.
- Study notes: this file is mostly about encoding C++ mutation heuristics into matcher form; understanding the boundary between “expression mutation” and “pointee mutation” matters.

## `sources/llvm-project/clang/lib/Analysis/FixitUtil.cpp`
- Purpose: source-text extraction helpers used by analyses/fix-it generation, especially for variable declarators, pointee types, and expression text.
- Important symbols: `getPointeeTypeText()` extracts pointee spelling from pointer declarators using `TypeLoc`; `getPointee2TypeText()` does similar for references-to-pointers; `getBeginLocOfNestedIdentifier()`, `getVarDeclIdentifierLoc()`, and `getVarDeclIdentifierText()` recover identifier locations/text; `getRangeText()` and `getExprText()` are general literal-source helpers.
- Dependencies and integration: relies on `Lexer`, `SourceManager`, `LangOptions`, `TypeLoc`, qualifiers, and AST matcher support from the header side.
- Behavioral details: explicitly declines unsupported declarator spellings, macro-heavy cases, invalid locations, and `auto`-like missing `TypeLoc` detail; qualifier text may be returned separately because `TypeLoc` source ranges do not cover qualifiers cleanly.
- Risks: source extraction is fragile around macros, complex declarators, and implicit/rewritten types; `getPointee2TypeText()` dereferences the result of `getRangeText()` without rechecking optional validity at the end.
- Study notes: the main lesson is that fix-it text recovery is syntactic, not semantic; many “should work” C++ type spellings are intentionally refused to avoid producing bad edits.

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/ASTOps.cpp`
- Purpose: AST utilities for the flow-sensitive framework, covering CFG-omitted-node stripping, field discovery, init-list-to-field mapping, and declaration-reference collection.
- Important symbols: `ignoreCFGOmittedNodes()` strips `ExprWithCleanups`, `ConstantExpr`, and parens; `getObjectFields()` and `containsSameFields()` describe record field sets across class hierarchies; `RecordInitListHelper` maps base/member initializers to init expressions for record init lists; `ReferencedDeclsVisitor` gathers referenced globals, locals, functions, fields, constructor inits, and lambda-captured outer parameters.
- Dependencies and integration: depends on AST decl/expr/type APIs, `StorageLocation`, `AnalysisASTVisitor`, and dataflow-side `ReferencedDecls`/`FieldSet` types.
- Behavioral details: record-field collection walks base classes and ignores unnamed bitfields when aligning `InitListExpr` elements to fields; accessor-like methods returning a member directly are modeled as field references.
- Risks: class-hierarchy field collection explicitly does not precisely handle non-virtual diamond inheritance; lambda capture collection is intentionally broader than “referenced in body”; accessor detection is heuristic and only recognizes trivial one-return-statement bodies.
- Study notes: this file provides the semantic “surface area” the dataflow engine models; `ReferencedDeclsVisitor` is especially important for pruning/field modeling decisions.

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/AdornedCFG.cpp`
- Purpose: builds `AdornedCFG`, a CFG plus auxiliary indexing/metadata needed by flow-sensitive analyses.
- Important symbols: `buildStmtToBasicBlockMap()` maps statements and certain terminators/conditions to blocks; `findReachableBlocks()` performs reachability from `ENTRY`; `buildContainsExprConsumedInDifferentBlock()` marks blocks containing child expressions evaluated in other blocks; `AdornedCFG::build()` validates input and constructs a CFG with rich `BuildOptions`.
- Configuration: `CFG::BuildOptions` enable pruning false edges, implicit/temporary destructors, initializers, default-init exprs, lifetime info, parameter lifetimes, and `setAllAlwaysAdd()` so subexpressions are always materialized into CFG blocks.
- Dependencies and integration: depends on `CFG`, `ASTContext`, `FunctionDecl`, `llvm::Expected`, bitvectors, dense maps/sets; used by the broader dataflow context as the canonical analyzed CFG form.
- Risks: only supports non-ObjC C++; rejects templated declarations outright; statement-to-block association depends on special-case ordering for terminators and conditions.
- Study notes: the important output is not just the CFG, but the extra maps that let transfer functions reason about statement placement and cross-block expression consumption.

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/Arena.cpp`
- Purpose: allocation/canonicalization arena for logical formulas and flow-sensitive values, plus a tiny parser for testing/debugging formula strings.
- Important symbols: `Arena::makeAtomRef`, `makeAnd`, `makeOr`, `makeNot`, `makeImplies`, and `makeEquals` intern and simplify formulas; `makeIntLiteral()` and `makeBoolValue()` create canonical value objects; `parseFormula()` parses a small formula language via the internal recursive `parse()` helper and reports `FormulaParseError`.
- Dependencies and integration: depends on `Formula`, `Value`, `llvm::DenseMap`, `APInt`, and `llvm::Expected/Error`; this is core infrastructure for symbolic constraints in dataflow analyses.
- Behavioral details: commutative ops canonicalize operand order by pointer address; constructors apply local simplifications such as idempotence, literal folding, and double-negation elimination; bool formulas map to `AtomicBoolValue` when possible.
- Risks: canonical ordering by raw pointer address is explicitly nondeterministic across processes; parser grammar is intentionally tiny and recursive; integer-literal interning keys on `APInt`.
- Study notes: this file is central to symbolic-state deduplication; the simplification rules here directly affect solver load and equality behavior elsewhere.

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/CMakeLists.txt`
- Purpose: build definition for the `clangAnalysisFlowSensitive` library and its bundled HTML logger resources.
- Important configuration: library sources include CFG/dataflow/formula/solver/logger/value/transfer components; `LINK_LIBS` are `clangAnalysis`, `clangAST`, `clangASTMatchers`, `clangBasic`, and `clangLex`; `DEPENDS` includes generated resource target `clangAnalysisFlowSensitiveResources`.
- Resource pipeline: `add_custom_command` runs `utils/bundle_resources.py` with `Python3_EXECUTABLE` to generate `HTMLLogger.inc` from HTML/CSS/JS assets, and `clangAnalysisFlowSensitiveResources` depends on that output.
- Integration role: adds `Models` subdirectory, making this the top-level CMake entry for the flow-sensitive analysis subsystem.
- Risks: HTML logging build depends on Python and the bundling script/assets being present; generated resource target ordering matters for successful compilation.
- Study notes: useful for identifying compilation unit boundaries and logger resource generation, not for runtime semantics.

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/CNFFormula.cpp`
- Purpose: converts symbolic boolean `Formula` graphs into CNF with bounded clause size and lightweight preprocessing.
- Important symbols: `CNFFormulaBuilder` tracks unit clauses and simplifies/elides literals while building; `CNFFormula` stores clauses via flat `Clauses` plus `ClauseStarts`; `buildCNF()` assigns variables to subformulas, emits Tseitin-style constraints for each operator kind, and performs a final unit-clause simplification pass.
- Dependencies and integration: depends on `CNFFormula.h`, `Formula`, dense maps/sets, and queues; forms the SAT-facing representation used by solvers in the flow-sensitive subsystem.
- Behavioral details: top-level formulas are asserted true via unit clauses; each operator kind (`And`, `Or`, `Not`, `Implies`, `Equal`) has explicit CNF encodings; repeated subformulas share variables.
- Risks: preprocessing is intentionally incomplete and only catches contradictions implied by observed unit clauses; clause simplification assumes small clauses and distinct literals; correctness relies on the operator encodings and variable map consistency.
- Study notes: this is classic linear-size Tseitin conversion with some local simplification; reading the per-operator encodings is the key to validating solver behavior.

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/DataflowAnalysisContext.cpp`
- Purpose: owns shared symbolic/dataflow state for analyses, including modeled fields, stable storage locations, flow-condition formulas, solver interaction, logging, and cached `AdornedCFG`s.
- Important symbols: modeled-field management via `computeModeledFields()` / `getModeledFields()` / `addModeledFields()`; storage-location factories such as `createStorageLocation()`, `createRecordStorageLocation()`, and stable-location getters for decls/exprs; flow-condition API via `addInvariant()`, `addFlowConditionConstraint()`, `forkFlowCondition()`, `joinFlowConditions()`, `flowConditionImplies()`, `flowConditionAllows()`, `equivalentFormulas()`, and dependency traversal helpers; `exportLogicalContext()` / `initLogicalContext()` serialize logical state shape; `getAdornedCFG()` caches per-function CFGs.
- Dependencies and integration: depends on `ASTOps`, `Formula`, `Logger`, `SimplifyConstraints`, `Value`, `AdornedCFG`, LLVM command-line support, filesystem utilities, and a pluggable `Solver`.
- Configuration: hidden command-line option `-dataflow-log` enables textual stderr logging or HTML-per-function logs in a directory; context-sensitive mode broadens modeled fields because allocations and field accesses can cross function boundaries.
- Risks: solver reasoning depends on incremental formula construction quality; modeled-field filtering can trade precision for performance; `getAdornedCFG()` asserts successful CFG build rather than propagating build errors; logging path creation and file output are best-effort.
- Study notes: this is the control center of the flow-sensitive framework; the most important conceptual split is between concrete storage-location graphs and symbolic flow-condition formulas.
