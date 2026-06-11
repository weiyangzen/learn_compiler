## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/StreamChecker.cpp`
- Purpose: path-sensitive model for `FILE *` APIs; tracks open/close/failure, stream error flags, EOF/error transitions, indeterminate file position, and leak/use-after-close diagnostics.
- Important symbols/configuration: `StreamErrorState`, `StreamState`, `StreamMap` program-state map, `FnDescription`/`CallDescriptionMap`, `StreamOperationEvaluator`, bug types for null stream, closed stream, open failure, illegal `whence`, EOF misuse, indeterminate position, and leaks. Checker options: `PedanticMode` and `TestMode`.
- Dependencies: heavy use of analyzer state/constraint APIs, `CallEvent`, `CheckerContext`, `NoOwnershipChangeVisitor`, AST matchers for leak-path notes, macro expansion via `tryExpandAsInteger`, and std stream declaration discovery from TU.
- Integration role: hooks `PreCall`, `eval::Call`, `DeadSymbols`, `PointerEscape`, and TU AST traversal. Models a large libc stream surface (`fopen`, `freopen`, `fread`, `fseek`, `fflush`, `feof`, etc.) and injects precise return-value/state branches.
- Risks: modeling is intentionally approximate in places (`fscanf`, `fseek` failure semantics, EOF/error coalescing, pointer escape optimism). `fflush(NULL)` clears tracked error states for all streams. Unknown or escaped streams stop being modeled, which suppresses later diagnostics.
- Study notes: `FnDescriptions` is the dispatch table to read first. `ensure*` helpers gate diagnostics. Leak reporting relies on walking predecessor nodes to find acquisition sites and uses custom visitors for notes.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/StringChecker.cpp`
- Purpose: checks `std::basic_string` construction from `const char *` and reports null-pointer arguments.
- Important symbols/configuration: `StringChecker`, `BT_Null`, cached `StringConstCharPtrCtor`, and `TwoParamStdStringCtor` call description for the 2-arg constructor shape.
- Dependencies: `CallEvent`, `CheckerContext`, `CallDescription`, and analyzer assumption splitting.
- Integration role: `check::PreCall` only; recognizes the correct overload by excluding the `(const char*, size_t)` form and constrains/report-null on the first argument.
- Risks: very narrow scope; only this constructor family is modeled. `SizeTypeTy` exists but is unused in this snippet.
- Study notes: overload filtering is semantic-lite but practical: pointer first arg plus second arg not equal to `size_t`.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/TaggedUnionModeling.h`
- Purpose: shared helpers for tagged-union-like modeling, specifically documented as backing `StdVariantChecker.cpp`.
- Important symbols/configuration: predicates like `isCopyConstructorCall`, `isMoveAssignmentCall`, `isStdVariant`, plus templates `removeInformationStoredForDeadInstances` and `handleConstructorAndAssignment`.
- Dependencies: `ProgramState`, `CallEvent`, `CheckerContext`, `MemRegion`, and a caller-supplied `TypeMap` program-state trait.
- Integration role: provides reusable state-transfer logic for copy/move/value construction and region invalidation cleanup.
- Risks: value-constructor path assumes the active alternative can be derived from `ArgSVal.getType(...).getPointeeType()`, so callers must ensure the representation matches that expectation. System-header calls are skipped during invalidation cleanup.
- Study notes: this is infrastructure, not a checker; actual diagnostics and type-map definitions live elsewhere.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/Taint.cpp`
- Purpose: core taint-state implementation for the analyzer, covering full-symbol and partial-subregion taint.
- Important symbols/configuration: `TaintMap`, `DerivedSymTaint`, `TaintedSubRegions`, `addTaint/removeTaint`, `addPartialTaint`, `isTainted`, `getTaintedSymbolsImpl`.
- Dependencies: `ProgramStateTrait`, `StoreManager`, `LazyCompoundVal`, symbol hierarchy classes (`SymbolCast`, `SymbolDerived`, `SymbolRegionValue`), and analyzer options via `MaxTaintedSymbolComplexity`.
- Integration role: low-level library used by taint-producing and taint-consuming checkers; propagates taint through symbols, regions, derived symbols, casts, indices, and some lazy compound bindings.
- Risks: partial-taint region matching is incomplete for overlapping layouts such as unions; complexity cutoff can suppress taint queries on large symbolic expressions. Taint is tag-based and equality on tag kind matters.
- Study notes: the recursive `getTaintedSymbolsImpl` overload set is the key logic. `addTaint(SVal)` has a special path for lazy compound values to mass-taint structured returns.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/TaintTesterChecker.cpp`
- Purpose: testing-only checker that emits a report whenever an expression is tainted.
- Important symbols/configuration: `TaintTesterChecker`, `BT`, `checkPostStmt(const Expr *)`.
- Dependencies: `taint::isTainted`, `CheckerContext`, bug reporting.
- Integration role: simple harness for validating taint propagation behavior in tests.
- Risks: reports on every tainted expression post-visit, so it is intentionally noisy and unsuitable for production diagnostics.
- Study notes: there is no filtering or path refinement beyond `isTainted`.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/TestAfterDivZeroChecker.cpp`
- Purpose: detects patterns where a value is used as a divisor first and only compared to zero later.
- Important symbols/configuration: `ZeroState`, `DivZeroMap` set trait, `DivisionBRVisitor`, and checker callbacks `PreStmt<BinaryOperator>`, `BranchCondition`, `EndFunction`.
- Dependencies: symbolic values, stack-frame identity, block IDs, bug visitors.
- Integration role: records divisor symbols on division/rem operations, checks later branch conditions for comparisons against zero or truthiness tests, and cleans function-local state on return.
- Risks: symbol/block/frame keyed state is heuristic; equivalent values not represented by the same symbol are missed. The checker skips already-proven-zero divisors rather than diagnosing division-by-zero itself.
- Study notes: this is a historical/test-style checker focused on ordering, not full arithmetic safety.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/TraversalChecker.cpp`
- Purpose: debug utilities that print traversal information directly to `stdout`.
- Important symbols/configuration: `TraversalDumper` prints begin/end function markers; `CallDumper` prints pre/post call events and return values with indentation by location-context depth.
- Dependencies: `CheckerContext`, `CallEvent`, `llvm::outs()`.
- Integration role: used by tests/manual debugging rather than normal diagnostics; no bug reports.
- Risks: comments already note likely obsolescence. Direct stdout printing bypasses normal analyzer filtering and reporting infrastructure.
- Study notes: both checkers are extremely small; usefulness is mostly in legacy test support.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/TrustNonnullChecker.cpp`
- Purpose: adds trusted nullability assumptions from system APIs and selected Foundation dictionary semantics.
- Important symbols/configuration: `NonNullImplicationMap`, `NullImplicationMap`, selector cache for `NSDictionary`/`NSMutableDictionary` keyed subscripting and setter methods, `ComplexityThreshold`.
- Dependencies: nullability annotations, Objective-C message modeling, `eval::Assume`, symbol graph traversal, `interfaceHasSuperclass`.
- Integration role: on trusted system-header calls, constrains `_Nonnull` returns non-null; on dictionary reads/writes, records implications between key and returned object or constrains keys non-null for setters; drops dead implication entries.
- Risks: only trusts system headers and non-protocol ObjC methods. Implication propagation is limited to symbol complexity <= 10 and only one-step recorded mappings.
- Study notes: the semantic inversion in `addImplication` is easy to misread; it uses separate maps for `(A != 0) => (B != 0)` and `(A == 0) => (B == 0)`.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/TrustReturnsNonnullChecker.cpp`
- Purpose: constrains pointer returns from declarations annotated `returns_nonnull`.
- Important symbols/configuration: `TrustReturnsNonnullChecker::checkPostCall`, `isNonNullPtr`, `ReturnsNonNullAttr`.
- Dependencies: declaration attributes, `CallEvent`, analyzer `assume`.
- Integration role: lightweight post-call refinement; if a call returns a pointer and the declaration has `ReturnsNonNullAttr`, the return location is assumed non-null.
- Risks: trusts the declaration blindly; no system-header or receiver-null caveats like `TrustNonnullChecker`.
- Study notes: this checker is intentionally minimal and attribute-driven.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/UnconditionalVAArgChecker.cpp`
- Purpose: reports variadic functions whose execution path from function entry unconditionally reaches `va_arg()`.
- Important symbols/configuration: `HasUnconditionalPath` state trait storing a `FunctionDecl *`, callbacks for begin/end function, branch conditions, and `PreStmt<VAArgExpr>`.
- Dependencies: function/variadic metadata, `BasicBugReport`, `formatv`.
- Integration role: marks variadic functions as being on an unconditional path until any branch condition is evaluated; a reached `va_arg` on that path produces a non-path-sensitive warning.
- Risks: intentionally only partially path-sensitive. Any branch resets tracking, even if current state makes one side impossible. Nested/inlined variadic calls can overwrite outer tracking.
- Study notes: the checker diagnoses API design/contract issues, not runtime state misuse of a concrete `va_list`.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/UndefBranchChecker.cpp`
- Purpose: reports branch conditions that evaluate to undefined/garbage values.
- Important symbols/configuration: `UndefBranchChecker`, nested `FindUndefExpr` helper that recursively locates the most specific undefined subexpression.
- Dependencies: `check::BranchCondition`, `ProgramState`, bugreporter expression tracking, ObjC collection stmt exclusion.
- Integration role: creates a sink on undefined branch conditions, then uses predecessor state when possible to highlight the deepest undefined subexpression.
- Risks: recursive “most nested undefined expr” heuristic may not always isolate the true source. Only branch conditions are handled here.
- Study notes: the predecessor `PostStmt` special case is important because the error sink node may have less useful subexpression state.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/UndefCapturedBlockVarChecker.cpp`
- Purpose: detects block literals that capture uninitialized local variables.
- Important symbols/configuration: `UndefCapturedBlockVarChecker`, `FindBlockDeclRefExpr`, `checkPostStmt(const BlockExpr *)`.
- Dependencies: `BlockDataRegion`, captured-region APIs, `trackStoredValue`, block/capture AST info.
- Integration role: after block creation, iterates referenced vars, skips block-qualified/non-local-storage vars, and reports if the original captured value is `UndefinedVal`.
- Risks: recursive AST search for the matching `DeclRefExpr` is syntactic and first-match only. It only checks captures at block formation time.
- Study notes: uses the original region rather than the block’s captured region to inspect the enclosing frame’s initialization state.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/UndefResultChecker.cpp`
- Purpose: reports binary-operator results that are undefined, with operand-oriented messaging when possible.
- Important symbols/configuration: `UndefResultChecker`, helper `isArrayIndexOutOfBounds`, suppression for functions named `swap`.
- Dependencies: dynamic extent utilities, `ElementRegion`, in-bounds assumptions, bugreporter expression tracking.
- Integration role: `PostStmt<BinaryOperator>` hook; if result `SVal` is undefined, it identifies whether LHS or RHS is undefined and emits a tailored message.
- Risks: “swap” suppression is name-based and broad. Array-out-of-bounds explanation is only added for array subscript expressions where bounds are provably violated.
- Study notes: this checker covers undefined results of non-assignment binary operators; undefined assignments are handled separately.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/UndefinedArraySubscriptChecker.cpp`
- Purpose: reports array subscripts whose index expression is undefined.
- Important symbols/configuration: `UndefinedArraySubscriptChecker`, `BT`, `checkPreStmt(const ArraySubscriptExpr *)`.
- Dependencies: `CXXConstructorDecl` metadata for defaulted-constructor suppression, expression tracking.
- Integration role: pre-statement check on subscripting; emits a sink/report before further evaluation when the index is `undef`.
- Risks: suppresses defaulted constructor cases because Sema may synthesize anonymous array variables during generated copy code, so some real issues in such contexts may be hidden.
- Study notes: very narrow checker; only index undefinedness, not bounds.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/UndefinedAssignmentChecker.cpp`
- Purpose: reports stores/assignments of undefined values.
- Important symbols/configuration: `UndefinedAssignmentChecker`, `checkBind`, custom message construction for unary ops, compound assignments, decl init, and implicit constructors; `swap` suppression.
- Dependencies: `check::Bind`, stack-frame declaration lookup, bugreporter expression tracking.
- Integration role: hooks every bind; if RHS `SVal` is `undef`, emits an error node and tailored diagnostic, sometimes naming the affected implicit-constructor field.
- Risks: messaging logic inspects only a few AST shapes and stops early; other store forms fall back to the generic bug type description.
- Study notes: unlike `UndefResultChecker`, this checker is about the act of storing an undefined value, not producing one.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/UndefinedNewArraySizeChecker.cpp`
- Purpose: warns when `new[]` element count is undefined.
- Important symbols/configuration: `UndefinedNewArraySizeChecker`, `BugType BT`, `checkPreCall`, `HandleUndefinedArrayElementCount`.
- Dependencies: `CXXAllocatorCall`, `CallEvent`, expression tracking.
- Integration role: pre-call modeling for C++ allocator calls; only array allocations are inspected, and only when size value is `undef`.
- Risks: limited to C++ and to analyzer’s `CXXAllocatorCall` abstraction. Does not reason about negative or overflowed sizes here.
- Study notes: registration is gated by `LangOpts.CPlusPlus`.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/UninitializedObject/UninitializedObject.h`
- Purpose: shared API/docs for the uninitialized-object checker family.
- Important symbols/configuration: `UninitObjCheckerOptions`, abstract `FieldNode`, `FieldChainInfo`, `FindUninitializedFields`, helpers `isPrimitiveType`, `isDereferencableType`, `getVariableName`, and `UninitFieldMap`.
- Dependencies: analyzer `CheckerContext`, `FieldRegion`, immutable lists, `llvm::FoldingSetNodeID`.
- Integration role: defines the data model for building “field chains” and collecting note messages about uninitialized fields/pointees after constructor analysis.
- Risks: comments note intentionally incomplete array/union handling and pointer-dereference heuristics. `FieldNode` lifetime rules are strict because chains store references to stack-allocated temporary nodes during traversal.
- Study notes: the long header comment is essential; it explains checker options and the conceptual object-tree traversal used by the implementation.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/UninitializedObject/UninitializedObjectChecker.cpp`
- Purpose: implementation of object-field analysis after user-provided constructors finish.
- Important symbols/configuration: `AnalyzedRegions` state set, checker `UninitializedObjectChecker`, concrete `FieldNode` subclasses `RegularField` and `BaseClass`, `FindUninitializedFields` methods, registration-time option parsing and regex validation.
- Dependencies: `UninitializedObject.h`, AST matchers, dynamic type/region APIs, regex, bug reporting.
- Integration role: `checkEndFunction` analyzes the constructed region for uninitialized subfields unless the object will be analyzed later as part of an enclosing object; `checkDeadSymbols` prunes `AnalyzedRegions`.
- Risks: unions are effectively unsupported (`isUnionUninit` always false), arrays are treated as initialized, guarded-field analysis is syntactic, and multiple inheritance note formatting has a documented ambiguity.
- Study notes: `willObjectBeAnalyzedLater` prevents duplicate reports for nested construction. Non-pedantic mode suppresses reports when nothing in the object appears initialized.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/UninitializedObject/UninitializedPointee.cpp`
- Purpose: pointer/reference/pointee portion of uninitialized-object analysis.
- Important symbols/configuration: `LocField`, `NeedsCastLocField`, `CyclicLocField`, `DereferenceInfo`, `FindUninitializedFields::isDereferencableUninit`, `dereference`, `isVoidPointer`.
- Dependencies: `UninitializedObject.h`, typed regions, symbolic dereference through state, dynamic location types.
- Integration role: decides whether a pointer/reference field itself is uninitialized, whether to recurse into its pointee, whether a cast-back note is needed, and whether a cyclic self-reference should be reported specially.
- Risks: unknown/concrete-null-like locs are treated as initialized enough to stop. Dereference logic is heuristic and follows dynamic types/regions until it reaches a non-dereferenceable pointee or detects a cycle.
- Study notes: `CheckPointeeInitialization` controls whether this path is even explored; otherwise initialized pointer values terminate analysis early.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/UnixAPIChecker.cpp`
- Purpose: two Unix API checkers: misuse checking for selected APIs (`open`, `openat`, `getdelim`/`getline`, `pthread_once`) and portability checking for zero-byte allocations (`malloc`, `calloc`, `realloc`, `alloca`, `valloc`, etc.).
- Important symbols/configuration: `OpenVariant`, fallback macro expansion for `O_CREAT`, `UnixAPIMisuseChecker`, `UnixAPIPortabilityChecker`, bug types per API family, `EnsurePtrNotNull`, `EnsureGetdelimBufferAndSizeCorrect`, `BasicAllocationCheck`.
- Dependencies: target info + preprocessor macro expansion, dynamic extent queries, pointer/null constraints, function-name matching outside namespaces.
- Integration role: `PreCall` handles API contract checks; `PreStmt<CallExpr>` handles allocation-size portability warnings. Registration instantiates misuse checker with AST/preprocessor context.
- Risks: function recognition is name-based and ignores namespace-qualified lookalikes only at the namespace level. `O_CREAT` checking depends on macro extraction/fallbacks. `getdelim` buffer-size reasoning only works when relevant pointee/dynamic extent info is available.
- Study notes: the file is really two independent checkers sharing the same translation unit.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/UnreachableCodeChecker.cpp`
- Purpose: post-analysis unreachable-code detection using the explored graph plus CFG traversal.
- Important symbols/configuration: `UnreachableCodeChecker::checkEndAnalysis`, `reachable/visited` block sets, helpers `FindUnreachableEntryPoints`, `getUnreachableStmt`, `isInvalidPath`, `isEmptyCFGBlock`.
- Dependencies: `ExplodedGraph`, CFG/ParentMap, `BugReporter`, helper predicates like `containsMacro`, `containsEnum`, `containsBuiltinOffsetOf`.
- Integration role: after analysis completes without remaining work, it marks CFG blocks seen in top-frame `BlockEntrance` nodes and reports unvisited executable blocks after several false-positive filters.
- Risks: lots of heuristic suppression: template instantiations, default labels, builtin unreachable markers, macro `do { } while(0)` patterns, certain path-condition forms, system headers. Dead-path identification depends on complete analysis coverage.
- Study notes: unlike path diagnostics from normal checkers, this is a CFG/post-pass over visited graph nodes.

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/VAListChecker.cpp`
- Purpose: tracks `va_list` lifecycle and misuse: uninitialized use, double init, bad copy/end, and leaks from missing `va_end`.
- Important symbols/configuration: `VAListState` enum, `VAListStateMap`, `describeState`, accepted `v*printf`/`v*scanf` call table, call descriptions for `__builtin_va_start`, `__builtin_va_copy`, `__builtin_va_end`, and `VAListBugVisitor`.
- Dependencies: `CallDescription`, `CallEvent`, `MemRegion` modeling, path bug visitors, formatted messages.
- Integration role: `PreCall` checks lifecycle operations and library consumers of `va_list`; `PreStmt<VAArgExpr>` checks `va_arg`; `DeadSymbols` reports leaked initialized `va_list`s and prunes state.
- Risks: region extraction for `va_list` is ABI-sensitive and partly heuristic, especially when modeled as arrays or parameter indirections. Leak uniquing walks predecessors under assumptions about stack-frame rarity.
- Study notes: default state is `Unknown` for symbolic-base regions and `Uninitialized` otherwise; that distinction affects when warnings are emitted versus tolerated.
