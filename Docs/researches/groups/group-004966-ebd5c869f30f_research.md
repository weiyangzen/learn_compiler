## `sources/llvm-project/clang/lib/Sema/SemaConcept.cpp`
Purpose: implements Clang semantic analysis for C++ constraints/concepts: validating atomic constraint expressions, normalizing constraint syntax into `NormalizedConstraint` trees, checking satisfaction under template substitution, diagnosing failures, and performing subsumption/partial-ordering comparisons.

Important symbols/configuration:
- `LogicalBinOp`: normalizes builtin / overloaded `&&` and `||` so constraint code can recurse uniformly and rebuild bool AST nodes.
- `Sema::CheckConstraintExpression`: enforces atomic-constraint shape (`bool` constant expression), with parser-recovery hints for likely missing parentheses.
- `ConstraintSatisfactionChecker`: main evaluator for `AtomicConstraint`, `FoldExpandedConstraint`, `ConceptIdConstraint`, and `CompoundConstraint`; handles substitution, constant evaluation, short-circuiting, and optional rebuilt expression output.
- `HashParameterMapping` + `UnsubstitutedConstraintSatisfactionCache` / `SatisfactionCache`: memoization keys for unsubstituted constraint satisfaction and final satisfaction results.
- `SubstituteParameterMappings`: computes/substitutes concept parameter mappings used by normalization and subsumption.
- `SubsumptionChecker`: converts normalized constraints to DNF/CNF over canonicalized literals and implements `[temp.constr.order]` subsumption, including C++26 fold-expanded constraints.
- Language/version gates: C++26 fold normalization only when `getLangOpts().CPlusPlus26`; parser precedence checks rely on `OperatorPrecedence`.

Dependencies:
- Heavily coupled to AST constraint nodes (`ASTConcept.h`, `ExprConcepts.h`), template substitution/deduction (`Template.h`, `TemplateDeduction.h`), `TreeTransform`, diagnostics, and function/lambda scope machinery.
- Uses `llvm::FoldingSetNodeID`, `DenseMap`, `SmallVector`, `SaveAndRestore`, `TimeTraceScope`.

Integration role:
- Central Sema entrypoints: `CheckConstraintSatisfaction`, `CheckFunctionConstraints`, `CheckFunctionTemplateConstraints`, `EnsureTemplateArgumentListConstraints`, `AreConstraintExpressionsEqual`, `IsAtLeastAsConstrained`, `MaybeEmitAmbiguousAtomicConstraintsDiagnostic`.
- Feeds overload resolution, redeclaration equivalence, template partial ordering, and concept diagnostics.
- Bridges AST normalization and semantic evaluation: concept-ids are expanded to referenced concept constraint-expressions, then wrapped back in `ConceptIdConstraint` for diagnostics/caching.

Risks:
- Cache correctness is subtle: keys combine canonical expr profiles, pack substitution indices, and parameter mappings; any missed dependence could mis-cache results.
- Recursion/self-dependence protection (`DiagRecursiveConstraintEval`, satisfaction stack) is essential to avoid infinite evaluation.
- Fold-expanded constraints and pack handling are fragile, especially `RemoveNonPackExpansionPacks` / `ArgPackSubstIndex` interactions.
- Diagnostics store serialized strings for substitution failures, not structured diagnostics, which is a fidelity/serialization compromise.

Study notes:
- Read in this order: `fromConstraintExpr`/normalization, `SubstituteParameterMappings`, `ConstraintSatisfactionChecker::Evaluate*`, then `SubsumptionChecker`.
- Pay attention to the distinction between “normalized constraint tree”, “parameter mapping”, and “substituted expression”; most complexity comes from keeping those layers separate.
- `ConceptIdConstraint` exists largely to preserve better diagnostics/caching around concept specializations even after normalization drills into the underlying concept definition.

## `sources/llvm-project/clang/lib/Sema/SemaConsumer.cpp`
Purpose: out-of-line definition for `SemaConsumer::anchor()`.

Important symbols/configuration:
- `void SemaConsumer::anchor() { }`: classic LLVM/Clang anchor method to force a vtable/typeinfo emission point for an abstract interface.

Dependencies:
- Only includes `clang/Sema/SemaConsumer.h`.

Integration role:
- Binary/tooling support file rather than semantic logic; keeps the abstract `SemaConsumer` interface linkable with a single TU owning the vtable anchor.

Risks:
- Essentially none; changes here mainly affect linkage/codegen organization, not behavior.

Study notes:
- This file is a marker of Clang’s common pattern for abstract base classes with virtual methods and no other non-inline definitions.

## `sources/llvm-project/clang/lib/Sema/SemaCoroutine.cpp`
Purpose: implements semantic analysis and AST lowering support for C++ coroutines: validating coroutine contexts, resolving promise/awaiter protocol pieces, synthesizing promise/allocation machinery, and constructing `CoroutineBodyStmt`.

Important symbols/configuration:
- Lookup helpers: `lookupPromiseType`, `lookupCoroutineHandleType`, `lookupCoroutineTraits`, `lookupMember`.
- Context validation: `isValidCoroutineContext`, `checkSuspensionContext`, `checkCoroutineContext`, `checkReturnStmtInCoroutine`.
- Await/yield building: `BuildOperatorCoawaitLookupExpr`, `BuildOperatorCoawaitCall`, `BuildUnresolvedCoawaitExpr`, `BuildResolvedCoawaitExpr`, `BuildCoyieldExpr`, `buildCoawaitCalls`.
- Promise/body synthesis: `buildCoroutinePromise`, `buildCoroutineParameterMoves`, `ActOnCoroutineBodyStart`, `CheckCompletedCoroutineBody`.
- `CoroutineStmtBuilder`: assembles promise decl, initial/final suspend, `get_return_object`, allocation/deallocation, `unhandled_exception`, fallthrough handling, and synthetic return paths.
- Allocation behavior is gated by `LangOpts().CoroAlignedAllocation`; exception-dependent behavior depends on `LangOpts().CXXExceptions`; MS x86 warns as unstable.

Dependencies:
- Uses many Sema expression/conversion/building facilities, `CoroutineStmtBuilder.h`, AST coroutine nodes (`CoawaitExpr`, `CoyieldExpr`, `CoreturnStmt`, `CoroutineBodyStmt`), builtin coroutine intrinsics (`__builtin_coro_*`), overload resolution, and scope tracking (`FunctionScopeInfo`).
- Interacts with standard library surface requirements: `std::coroutine_traits`, `promise_type`, `std::coroutine_handle`, `std::nothrow`, `std::align_val_t`.

Integration role:
- Drives the semantic contract between coroutine syntax and user-defined promise types.
- Converts raw `co_await` / `co_yield` / `co_return` syntax into resolved AST calls to `await_ready`, `await_suspend`, `await_resume`, `yield_value`, `return_value`, `return_void`, `initial_suspend`, `final_suspend`, etc.
- Final `CheckCompletedCoroutineBody` replaces the original body with a synthesized `CoroutineBodyStmt` wrapper used later by codegen/lowering.

Risks:
- Promise protocol lookup is diagnostic-heavy and easy to break: missing or malformed `promise_type`, `get_return_object`, `return_void`/`return_value`, `unhandled_exception`, allocator/deallocator selection.
- Allocation/deallocation selection is complex, especially aligned allocation, nothrow fallback, placement args, and ignoring type-aware operators.
- Cleanup/lifetime handling around awaiters is subtle; `ExprWithCleanups`, `MaterializeTemporaryExpr`, and `OpaqueValueExpr` are used to prevent temporaries from living incorrectly across suspend points.
- Coroutine validity depends on many context bans: constructors/destructors/main, constexpr/consteval, varargs, unevaluated contexts, catch handlers, VLAs, SEH interactions, GNU labels.

Study notes:
- Follow the lifecycle: keyword seen (`ActOnCoawaitExpr`/`ActOnCoyieldExpr`/`ActOnCoreturnStmt`) -> coroutine context establishment -> promise construction -> await protocol resolution -> end-of-function `CheckCompletedCoroutineBody` rewrite.
- `CoroutineStmtBuilder` is the best place to study synthesized coroutine structure.
- `buildCoawaitCalls` is the key semantic implementation of the awaiter protocol and temporary-lifetime strategy.
