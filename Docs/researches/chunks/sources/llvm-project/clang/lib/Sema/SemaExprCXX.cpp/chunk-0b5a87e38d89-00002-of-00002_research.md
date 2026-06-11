## `sources/llvm-project/clang/lib/Sema/SemaExprCXX.cpp`

**Purpose:**  
This chunk implements C++ semantic analysis for expression cleanup, temporary binding, member access, pseudo-destructor expressions, `noexcept`, discarded-value conversions, lambda capture finalization, Microsoft `__if_exists`, and C++20 requires-expression requirements.

**Important symbols / behavior:**

- Composite pointer type logic rebuilds common pointer/array/member-pointer types, including:
  - C++20 array-bound unification.
  - Objective-C object pointer / `void *` top-level compatibility.
  - pointer-to-member base/derived handling.
  - function pointer merging for `noexcept`, `noreturn`, and `CFIUncheckedCallee`.
  - optional operand conversion via `InitializationSequence`.

- `Sema::MaybeBindToTemporary`
  - Wraps non-glvalue C++ record/array prvalues in `CXXBindTemporaryExpr`.
  - Handles ARC retain/reclaim casts for Objective-C retainable return values.
  - Marks cleanups for non-trivial C structs and non-trivial C++ destructors.
  - Delays destructor checks for `decltype`.

- `MaybeCreateExprWithCleanups` / `MaybeCreateStmtWithCleanups`
  - Wrap expressions in `ExprWithCleanups` when semantic analysis recorded needed cleanups.
  - Statement cleanup support is currently implemented through a `StmtExpr` wrapper.

- `Sema::ActOnDecltypeExpression`
  - Applies special `decltype` rules that suppress top-level temporary introduction for certain call expressions.
  - Rebuilds parens/comma expressions when stripping delayed temporary binds.
  - Later validates delayed call return types and destructors unless in MSVC compatibility mode.

- Member access:
  - `noteOperatorArrows` reports bounded diagnostic notes for recursive `operator->`.
  - `ActOnStartCXXMemberReference` resolves `.` / `->` base object type, applies overloaded `operator->`, detects recursion/depth overflow, handles dependent types and Objective-C object pointers, and requires complete class types where needed.
  - `CheckArrow` is specialized for pseudo-destructor handling and may recover `p->` to `p.` diagnostics.

- Pseudo-destructors:
  - `BuildPseudoDestructorExpr` validates scalar/vector/matrix/object compatibility, ARC lifetime qualifiers, scope-type consistency, and constructs `CXXPseudoDestructorExpr`.
  - `ActOnPseudoDestructorExpr` overloads resolve identifier/template-id destructor names or decltype / pack-indexing type spellings.

- `BuildCXXNoexceptExpr`
  - Checks placeholder and unevaluated operand semantics.
  - Warns on side effects in unevaluated context outside dependent instantiation.
  - Builds `CXXNoexceptExpr` using `canThrow`.

- Discarded-value / full-expression handling:
  - `IgnoredValueConversions` applies C/C++ discarded-value rules, volatile handling, lifetime-extension materialization, function/array/lvalue conversions, and incomplete-type checks.
  - `ActOnFinishFullExpr` diagnoses unused results, unexpanded packs, completes expression checks, performs lambda potential-capture propagation, and wraps cleanups.

- Lambda capture support:
  - `VariableCanNeverBeAConstantExpression` helps decide if potential captures must become odr-uses.
  - `CheckIfAnyEnclosingLambdasMustCaptureAnyPotentialCaptures` propagates nested lambda captures through enclosing capture-capable lambdas and diagnoses uncapturable variables early.

- Microsoft extension:
  - `CheckMicrosoftIfExistsSymbol` performs lookup for `__if_exists` / `__if_not_exists`, returning exists / does-not-exist / dependent / error.

- Concepts / requires expressions:
  - `ActOnSimpleRequirement`, `ActOnTypeRequirement`, `ActOnCompoundRequirement`, `ActOnNestedRequirement`.
  - `BuildExprRequirement` computes requirement satisfaction, including `noexcept`, substitution failure, and return-type constraint satisfaction.
  - `ActOnStartRequiresExpr`, `ActOnFinishRequiresExpr`, `ActOnRequiresExpr` manage `RequiresExprBodyDecl`, local parameters, invalid defaults, explicit object parameters, and pack diagnostics.

**Dependencies visible in chunk:**

- AST node classes: `Expr`, `CallExpr`, `CXXBindTemporaryExpr`, `ExprWithCleanups`, `CXXPseudoDestructorExpr`, `CXXNoexceptExpr`, `RequiresExpr`, `StmtExpr`, `CompoundStmt`.
- Type system APIs: `QualType`, `ASTContext`, `PointerType`, `MemberPointerType`, `FunctionProtoType`, `ArrayType`, `ObjCObjectPointerType`, `CXXRecordDecl`.
- Semantic machinery: `InitializationSequence`, `InitializedEntity`, `LookupResult`, `CheckPlaceholderExpr`, `CheckUnevaluatedOperand`, `RequireCompleteType`, `LookupDestructor`, `DiagnoseUseOfDecl`, `CheckConstraintSatisfaction`.
- LLVM utilities: `SmallVector`, `ArrayRef`, `DenseMap`, `SmallPtrSet`, `reverse`.
- Language-option gates: C++ mode/version, ARC, ObjC runtime empty collections, MSVC compatibility, debugger casting, arrow recursion depth.

**Integration role:**

This chunk is central expression-sema glue. It sits between parser actions and AST construction, enforcing standard C++ rules while creating AST nodes with cleanup, lifetime, overload, constraint, and diagnostic metadata. Later compiler stages depend on these annotations for correct destruction, ARC ownership, unevaluated-expression behavior, code generation, and constraint diagnostics.

**Risks / sharp edges:**

- Cleanup state is global-ish through current evaluation context; missed or extra `Cleanup.setExprNeedsCleanups(true)` changes AST shape and destruction behavior.
- `decltype` handling intentionally delays some checks, so changes must preserve top-level bind stripping and delayed destructor/call validation.
- `operator->` recursion has both depth and cycle checks; diagnostics depend on keeping `OperatorArrows` accurate.
- Pseudo-destructor recovery mutates `ObjectType`, `OpKind`, and destructed type info after diagnostics; incorrect recovery can cascade misleading errors.
- Concept requirement satisfaction uses substitution under `SFINAETrap`; preserving dependent vs failed vs unsatisfied states is important for template diagnostics.
- Objective-C ARC paths mix C++ temporary logic with ownership casts; return-family and empty collection special cases are intentionally narrow.

**Study notes:**

- Read this chunk as several semantic “finishers”: member access start, pseudo-destructor construction, full-expression completion, and requires-expression construction.
- Track the distinction between immediate validation and delayed validation, especially for `decltype`, templates, and requires expressions.
- Many functions recover after diagnostics by constructing plausible AST nodes; this supports continued parsing and better follow-on diagnostics.
- The code repeatedly separates dependent cases from concrete cases. Dependent expressions usually preserve structure for instantiation-time checking instead of issuing hard errors immediately.
