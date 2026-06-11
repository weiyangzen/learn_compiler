## `sources/llvm-project/clang/lib/AST/DynamicRecursiveASTVisitor.cpp`
Purpose: implements `DynamicRecursiveASTVisitorBase<Const>` as a virtual, non-CRTP facade over `RecursiveASTVisitor`, while keeping `RecursiveASTVisitor` out of the public header to avoid template-instantiation and parse-cost leakage.

Important symbols/configuration:
- `Impl<Const>` is the core bridge: it inherits `RecursiveASTVisitor<Impl<Const>>`, stores `DynamicRecursiveASTVisitorBase<Const> &Visitor`, and forwards every DRAV-overridable hook back into virtual calls on `Visitor`.
- Traversal policy comes from mutable flags on `Visitor`: `ShouldVisitTemplateInstantiations`, `ShouldWalkTypesOfTypeLocs`, `ShouldVisitImplicitCode`, `ShouldVisitLambdaBody`.
- `shouldTraversePostOrder()` is hardcoded `false`; this file explicitly declines post-order support.
- `FORWARD_TO_BASE` / `FORWARD_TO_BASE_EXACT` generate default DRAV implementations that construct `Impl<Const>` and call the corresponding qualified `RecursiveASTVisitor` base implementation.
- Macro expansion over `DeclNodes.inc`, `StmtNodes.inc`, `TypeNodes.inc`, and `TypeLocNodes.def` mass-generates `Traverse*`, `Visit*`, and `WalkUpFrom*` forwarding.
- Explicit template instantiations at the end emit both `DynamicRecursiveASTVisitorBase<false>` and `<true>`.

Dependencies:
- Directly depends on `clang/AST/DynamicRecursiveASTVisitor.h` and `clang/AST/RecursiveASTVisitor.h`.
- ABI/interface coverage depends on Clang node-list `.inc`/`.def` files; adding new AST node kinds requires these macro-generated forwarders to remain aligned.

Integration role:
- This is the runtime-polymorphic adapter layer for AST traversals in Clang when callers want overrideable visitor methods without CRTP at the API boundary.
- Default behavior intentionally mirrors an uncustomized `RecursiveASTVisitor`, but overridden DRAV methods still intercept recursive calls made deep inside RAV.

Risks:
- New virtual hooks added to `DynamicRecursiveASTVisitorBase` must also be forwarded through `Impl`; otherwise derived overrides silently stop participating in recursive traversal.
- `const_cast` in forwarding macros is deliberate because RAV APIs are mostly non-const; correctness depends on visitors not mutating through logically-const traversals in invalid ways.
- Post-order traversal is unsupported; code expecting `RecursiveASTVisitor` post-order semantics will diverge here.

Study notes:
- Read `Impl` and the `FORWARD_TO_BASE` macros together; that is the whole dispatch trick.
- The file-level comment is unusually important: it explains why repeated tiny `Impl` constructions are acceptable and how virtual dispatch re-enters DRAV from CRTP code.

## `sources/llvm-project/clang/lib/AST/Expr.cpp`
Purpose: main implementation file for Clang `Expr` and many concrete expression AST nodes. It covers node construction/allocation, source-location behavior, dependence computation, semantic helpers, constant-initializer checks, side-effect analysis, null-pointer-constant detection, warning heuristics, and storage/layout details for many expression subclasses.

Important symbols/configuration:
- Core `Expr` helpers:
  - Tree-stripping/canonicalization routines such as `IgnoreImpCasts`, `IgnoreParenImpCasts`, `IgnoreUnlessSpelledInSource`, `IgnoreParenNoopCasts`, `getBestDynamicClassTypeExpr`, `skipRValueSubobjectAdjustments`.
  - Semantic classifiers: `isKnownToHaveBooleanValue`, `isUnusedResultAWarning`, `HasSideEffects`, `isConstantInitializer`, `isNullPointerConstant`, `isTemporaryObject`, `isBoundMemberFunction`, `findBoundMemberType`.
- Allocation/storage patterns:
  - Heavy use of `ASTContext::Allocate`, `totalSizeToAlloc`, and trailing objects for compact AST layout (`ConstantExpr`, `DeclRefExpr`, `MemberExpr`, `CallExpr`, `GenericSelectionExpr`, `OMPIteratorExpr`, etc.).
  - `ConstantExpr` has optimized result storage modes: `None`, `Int64`, `APValue`.
  - `static_assert(sizeof(SourceLocation) == 4 && sizeof(CXXOperatorCallExpr) <= 32)` shows hard size assumptions affecting AST binary layout.
- Dependence propagation is centralized via repeated `setDependence(computeDependence(...))` in constructors.
- String / predefined source metadata:
  - `PredefinedExpr::ComputeName` builds `__func__`/`__PRETTY_FUNCTION__`/MSVC-like strings.
  - `SourceLocExpr::EvaluateInContext` implements `__builtin_FILE`, `__builtin_FUNCTION`, `__builtin_source_location`, etc.
- Operator metadata:
  - `UnaryOperator::getOpcodeStr`, `BinaryOperator::getOpcodeStr`, overloaded-operator mappings, and cast-kind naming via `OperationKinds.def`.
- Analysis helpers embedded here:
  - `SideEffectFinder` and `NonTrivialCallFinder` are visitor-based walkers for semantic classification.
  - Overflow-sanitizer exclusion detection for patterns like `if (a + b < a)` is encoded by `getOverflowPatternBinOp` / `computeOverflowPatternExclusion`.

Dependencies:
- Broad AST and semantic dependencies: `APValue`, `ASTContext`, declaration/type nodes, dependence flags, `EvaluatedExprVisitor`, mangling, record layout, language options, lexer/preprocessor, target info, and LLVM support utilities.
- Macro-driven enum/string mappings rely on `clang/AST/StmtNodes.inc` and `clang/AST/OperationKinds.def`.
- Several routines integrate directly with language-mode switches from `LangOptions` (C++11/C23/MSVC/OpenCL/ObjC ARC/flex array levels/overflow sanitizer exclusions).

Integration role:
- This file is a central semantic backbone for AST consumers across parsing, Sema, diagnostics, constant evaluation, codegen, tooling, and refactoring.
- It defines how expressions are stored in-memory, how they report source ranges, and how downstream passes decide whether an expression is constant, side-effecting, ignorable, warning-worthy, or tied to special language builtins.
- Many target- or frontend-specific extensions live here too: SYCL stable names, HLSL matrix/vector access, OpenMP iterator/shaping expressions, OpenACC size markers, ObjC/ARC constructs, atomic builtins.

Risks:
- This file mixes semantic policy with memory-layout code; changing trailing-object counts, bitfields, or node sizes can break AST serialization/ABI assumptions or hidden invariants.
- Many routines intentionally “look through” implicit nodes; missing a new wrapper node can cause incorrect diagnostics, tooling matches, or constant-evaluation behavior.
- `isUnusedResultAWarning`, `HasSideEffects`, and `isConstantInitializer` encode diagnostic/codegen policy in large switches; new expression classes must be added carefully or they default to wrong behavior.
- `PredefinedExpr::ComputeName` and `SourceLocExpr::EvaluateInContext` are sensitive to language mode, declaration shape, and partially-formed AST states (for example lambda call operators without types yet).
- Overflow-pattern exclusion is heuristic and intentionally pattern-based; changes to expression normalization can affect sanitizer suppression.
- Multiple comments note deliberate approximations or FIXME behavior, such as string rendering, constant-initializer acceptance, and ObjC classification.

Study notes:
- Best entry points are the generic `Expr` utilities, not the constructors. `HasSideEffects`, `isUnusedResultAWarning`, `isConstantInitializer`, and `isNullPointerConstant` capture much of Clang’s expression semantics.
- For AST layout study, compare `Create`/`CreateEmpty` pairs and inspect where trailing objects are used.
- For language-extension coverage, scan the constructors/helpers for SYCL, ObjC, OpenMP, HLSL, OpenACC, and atomic expressions; they show how Clang folds frontend features into the shared AST layer.
