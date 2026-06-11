## `sources/llvm-project/clang/test/AST/ast-dump-openmp-teams-distribute-simd.c`
Purpose: exhaustive AST-dump regression for `#pragma omp target` + `#pragma omp teams distribute simd`, covering single-loop, nested-loop, and `collapse(1|2)` cases.

Important symbols/config:
- `test_one`..`test_five` are fixtures only.
- `RUN` uses `%clang_cc1 -fopenmp -ast-dump` and `FileCheck --match-full-lines -implicit-check-not=openmp_structured_block`.
- Checks focus on `OMPTargetDirective`, `OMPTeamsDistributeSimdDirective`, `OMPFirstprivateClause`, `OMPCollapseClause`, `CapturedStmt`/`CapturedDecl`, `OMPCapturedExprDecl`, and implicit runtime params such as `.global_tid.`, `.bound_tid.`, `dyn_ptr`, `.part_id.`, `.privates.`.

Dependencies/integration role:
- Depends on Clang OpenMP parsing/semantic lowering, AST outlining for target/teams regions, and AST dumper spelling.
- Acts as a high-detail contract for how OpenMP SIMD teams-distribute regions are represented after capture/outlining.

Risks/study notes:
- Very brittle: full-line matching and repeated implicit nodes make it sensitive to AST formatting, capture naming, and source-location drift.
- `collapse(2)` introduces linearized iteration-space expressions, including widened `long` arithmetic in some captured expressions.
- `test_five` is useful for studying partial collapse: only the first two loops are collapsed, while the third remains nested.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-teams-distribute.c`
Purpose: same coverage shape as the SIMD file, but for plain `#pragma omp teams distribute` without SIMD.

Important symbols/config:
- Fixtures `test_one`..`test_five`.
- `RUN` uses `%clang_cc1 -fopenmp -ast-dump` with full-line `FileCheck`.
- Key AST nodes are `OMPTargetDirective`, `OMPTeamsDistributeDirective`, `OMPFirstprivateClause`, `OMPCollapseClause`, `CapturedStmt`/`CapturedDecl`, and `OMPCapturedExprDecl`.

Dependencies/integration role:
- Exercises OpenMP target + teams-distribute lowering and AST dumping, especially capture records and collapsed-loop bookkeeping.
- Serves as the non-SIMD baseline to compare against the `teams distribute simd` variant.

Risks/study notes:
- Also brittle for the same reasons: implicit nodes, exact source columns, and AST printer details.
- `collapse(2)` again checks synthesized linearized trip-count expressions and type widening to `long`.
- The nested `for` loops intentionally reuse `i` to stress scope/capture handling rather than runtime behavior.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-teams.c`
Purpose: minimal AST regression for `#pragma omp target` containing `#pragma omp teams` over a null statement.

Important symbols/config:
- Single fixture `test`.
- `RUN` uses `%clang_cc1 -fopenmp -ast-dump`.
- Checks concentrate on `OMPTargetDirective`, `OMPTeamsDirective`, nested `CapturedStmt`/`CapturedDecl`, implicit outlined-function params, and `AlwaysInlineAttr`.

Dependencies/integration role:
- Validates the baseline outlining/capture structure for OpenMP teams regions before loop-related clauses complicate the tree.
- Good reference for the layered target-region + teams-region AST scaffolding.

Risks/study notes:
- Small but still structurally brittle because it asserts many implicit nodes.
- Useful as the simplest example of how Clang duplicates capture-related nodes for outlined OpenMP regions.

## `sources/llvm-project/clang/test/AST/ast-dump-overloaded-operators.cpp`
Purpose: verifies AST dumping of overloaded operator calls, both directly and after PCH serialization/deserialization.

Important symbols/config:
- `enum E`, `operator+(E,E)`, `operator,(E,E)`, and `test()`.
- Two `RUN` modes: plain `-ast-dump` and `-emit-pch` followed by `-include-pch ... -ast-dump-all /dev/null`.
- Checks target `CXXOperatorCallExpr`, `ImplicitCastExpr` with `FunctionToPointerDecay`, and `DeclRefExpr` to the overloaded operators.

Dependencies/integration role:
- Covers C++ operator overload resolution plus AST serialization stability.
- Ensures operator-call shape and callee references survive import/deserialization; the regex allows optional `imported` annotations.

Risks/study notes:
- Strict-whitespace checking makes formatting changes visible.
- Important detail: overloaded comma is represented as `CXXOperatorCallExpr`, not as builtin comma semantics.

## `sources/llvm-project/clang/test/AST/ast-dump-pack-indexing-crash.cpp`
Purpose: negative test for C++2c pack indexing recovery; invalid pack-indexing syntax must diagnose cleanly and not crash AST dumping.

Important symbols/config:
- Namespace `InvalidPacksShouldNotCrash`.
- Template `not_pack<T, V, Tp>()` and invalid uses `i...[0]`, `V...[0]`, `NotAPack...[0] a`, `T...[0] b`, `Tp...[0] c`.
- `RUN` uses `not %clang_cc1 -std=c++2c -ast-dump`.

Dependencies/integration role:
- Depends on parser/sema support for pack indexing and robust error recovery.
- Protects the AST dumper on malformed-but-parseable constructs in an evolving language feature area.

Risks/study notes:
- Error-recovery ASTs are inherently unstable; this test only asserts a few durable nodes.
- The checked `VarDecl` spellings show Clang still builds placeholder declarative structure for some invalid indexed types.

## `sources/llvm-project/clang/test/AST/ast-dump-ppc-types.c`
Purpose: target-dependent AST smoke test for PowerPC-only builtin vector/matrix-register typedefs.

Important symbols/config:
- Multiple `RUN` lines: PowerPC (`future`, `pwr10`, `pwr9`, `pwr8`) must expose `__dmr2048`, `__dmr1024`, `__vector_quad`, `__vector_pair`.
- Negative runs on `x86_64`, `arm`, and `riscv64` use alternate check prefixes to ensure absence.
- Checks target implicit `TypedefDecl` and `BuiltinType`.

Dependencies/integration role:
- Depends on target initialization logic in Clang for builtin types.
- ABI/tooling-relevant because these target-specific builtins affect type availability and downstream AST consumers.

Risks/study notes:
- Narrow textual test, but good at catching accidental cross-target leakage or renamed builtin spellings.
- Positive and negative target coverage makes it more than a single-target regression.

## `sources/llvm-project/clang/test/AST/ast-dump-pragma-json.c`
Purpose: validates JSON AST dumping of floating-point pragma state, especially `#pragma STDC FENV_ROUND` propagation into nested statements.

Important symbols/config:
- `func_16(float x, float y)` with outer `FE_TOWARDZERO` and inner `FE_UPWARD`.
- `RUN` uses `%clang_cc1 -ast-dump=json`.
- Checks are autogenerated and focus on `CompoundStmt` JSON, source ranges, `fpoptions.ConstRoundingMode`, plus nested `IfStmt`, `BinaryOperator`, `ReturnStmt`, and cast/reference nodes.

Dependencies/integration role:
- Depends on JSON AST schema and FPOptions tracking through pragmas.
- Confirms AST JSON carries semantic pragma effects, not just syntax.

Risks/study notes:
- Offset/line/column-heavy JSON checks are fragile under even small source edits.
- Study the two `CompoundStmt` nodes: the outer body shows one rounding mode, while the nested body reflects the overridden mode from the inner pragma.

## `sources/llvm-project/clang/test/AST/ast-dump-pragma-unroll.cpp`
Purpose: regression for value-dependent `#pragma unroll` handling in templates and how it surfaces as loop-hint attributes in the AST.

Important symbols/config:
- Template `value_dependent<Flag>(int n)`, `constexpr int N = 100`, helper lambdas `init`, `cond`, `iter`.
- Two pragmas: `#pragma unroll Flag ? 1 : N` and `#pragma unroll Flag ? 0 : N`.
- Checks look for `LoopHintAttr ... unroll UnrollCount Numeric` and `LoopHintAttr ... unroll Unroll Disable`.

Dependencies/integration role:
- Depends on parsing/evaluating pragma arguments in value-dependent template contexts and attaching loop-hint attrs.
- Covers the semantic distinction between positive unroll counts and `0` meaning disable.

Risks/study notes:
- This test is intentionally compact: it checks attribute kinds, not full loop subtrees.
- The duplicated expected attrs indicate the dump exposes multiple instances of these hints, which is worth keeping in mind when reading template AST output.

## `sources/llvm-project/clang/test/AST/ast-dump-ptrauth-json.cpp`
Purpose: JSON AST regression for pointer-authentication builtin/type spelling under ptrauth-enabled targets.

Important symbols/config:
- Runs on `arm64-apple-ios` and `aarch64-linux-gnu` with `-fptrauth-calls -fptrauth-intrinsics -std=c++11 -ast-dump=json`.
- Source uses `int d = __builtin_ptrauth_type_discriminator(int());` and `int * __ptrauth(1,1,123) p;`.
- Checks assert builtin name emission and exact qualified type spelling `"int *__ptrauth(1,1,123)"`.

Dependencies/integration role:
- Depends on ptrauth feature flags, target support, and JSON AST type rendering.
- ABI-relevant because ptrauth qualifiers affect type identity/spelling exposed to tooling.

Risks/study notes:
- Narrow assertions may miss unrelated JSON shape regressions, but they are well targeted at ptrauth syntax preservation.
- Cross-target coverage here is about JSON spelling consistency under two ptrauth-capable triples.
