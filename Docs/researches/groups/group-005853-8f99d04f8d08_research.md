## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_collapse_messages.cpp`
Purpose: negative parser/semantic test for `#pragma omp distribute parallel for collapse(...)` under both `-fopenmp` and `-fopenmp-simd`, across default/C++98/C++11 modes.

Important symbols/configuration:
- `tmain<T,S,N,ST>` and `main` duplicate cases in template and non-template contexts.
- `foobool(int)` forces non-constant expressions.
- `S1`/template parameter `S` exercise “does not refer to a value” diagnostics.
- `RUN:` lines use `-verify` and `-Wuninitialized`; diagnostics are encoded via `expected-error`, `expected-warning`, `expected-note`.

Dependencies/integration role:
- Depends on Clang’s OpenMP parser/semantic analysis and `-verify` test harness.
- Validates clause parsing, constant-expression checking, positive-integer requirements, duplicate `collapse` rejection, and required loop-nest depth enforcement.
- Template instantiation notes verify diagnostics survive dependent contexts.

Risks:
- Very diagnostic-string-sensitive; wording or note-location changes will break the test.
- Mixes syntax, semantic, and instantiation coverage in one file, so unrelated frontend changes can cause churn.

Study notes:
- `collapse` must parse as a parenthesized strictly positive integral constant expression.
- Value controls expected loop nest count; tests intentionally provide too few loops.
- Extra-token warnings and malformed parentheses are explicitly covered.

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_copyin_messages.cpp`
Purpose: negative semantic coverage for `copyin(...)` on `distribute parallel for`, mainly threadprivate eligibility and copy-assignment accessibility.

Important symbols/configuration:
- `S2`/`S3` have public assignment operators; `S4`/`S5` make assignment inaccessible to trigger private-member errors.
- `ST<T>::s`, globals `h/k/l/m`, and namespace `A::x`/`B::x`.
- `#pragma omp threadprivate(h, k, l, m)` and `threadprivate(x)` provide the only legal copyin candidates.
- Template `tmain<T,S,N>` mirrors `main` for dependent-context coverage.

Dependencies/integration role:
- Exercises OpenMP semantic checks that `copyin` names variables, that they are `threadprivate`, and that assignment used for copyin is accessible.
- Uses `-ferror-limit 100` to keep many diagnostics visible in one run.

Risks:
- Semantics depend on C++ access control and threadprivate handling; either subsystem changing can affect expected notes/errors.
- `ST<int>::s` is declared but not defined here; safe because test is compile-only.

Study notes:
- `copyin` rejects expressions/subscripts/types and non-threadprivate variables.
- Threadprivate alone is insufficient if copy assignment is inaccessible.
- Namespace aliasing (`B::x`) is tested to ensure canonical threadprivate tracking.

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_default_messages.cpp`
Purpose: diagnostics test for `default(...)` on `distribute parallel for`, including OpenMP 5.0 vs 5.1 behavior.

Important symbols/configuration:
- `RUN:` matrix toggles `-fopenmp-version=50` and `-DOMP51`.
- File-scope globals `x` and anonymous-namespace `y` are used to test explicit data-sharing under 5.1 `default(firstprivate|private)`.
- `tmain<T,N>` plus `main` cover templated and non-templated contexts.

Dependencies/integration role:
- Verifies accepted `default` kinds (`none`, `shared`, and under 5.1 also `private`, `firstprivate`).
- Checks duplicate `default` rejection and enforcement that `default(none)` requires explicit data-sharing for `argc`.
- Nested `#pragma omp parallel default(none)` cases verify interaction with enclosing regions.

Risks:
- Version-gated expectations are brittle if Clang’s OpenMP version policy changes.
- Shared diagnostics between target/teams/distribute-parallel-for scopes can shift note counts.

Study notes:
- The test is about data-sharing semantics, not runtime behavior.
- Under `OMP51`, globals touched inside `default(firstprivate/private)` still require explicit attributes in this context.

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_dist_schedule_messages.cpp`
Purpose: parser/semantic diagnostics for `dist_schedule(static[, chunk])` on `distribute parallel for`.

Important symbols/configuration:
- `RUN:` uses macOS x86_64 triple and both `-fopenmp` / `-fopenmp-simd`.
- `tmain<T,N>` creates dependent integral and non-integral expressions; `argv` supplies `char *` expressions to trigger type errors.
- `S1` forward declaration triggers “does not refer to a value”.

Dependencies/integration role:
- Validates that only `static` is accepted as schedule kind for `dist_schedule`.
- Checks optional chunk expression typing, duplicate clause rejection, extra-token warning behavior, and bad-expression parsing.
- Uses template instantiation so errors are checked both before and after substitution.

Risks:
- The `expected-error2`/`expected-error3` style count annotations are sensitive to exact duplication of diagnostics between template and non-template paths.
- Any change in accepted schedule syntax or recovery can cause broad failures.

Study notes:
- `dist_schedule` here is purely frontend syntax/type checking.
- Chunk must be integral or unscoped enum; pointer-typed conditional expressions are explicitly rejected.

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_firstprivate_codegen.cpp`
Purpose: codegen regression test for `firstprivate` lowering on `target teams distribute parallel for`, including host fallback, nested outlined regions, lambdas, arrays, references, class types, and 32-bit vs 64-bit ABI differences.

Important symbols/configuration:
- `S<T>` is a small class with constructors/destructor and conversion operator; used to force object copy/destruction paths.
- `tmain<T>()` and `main()` each build firstprivate sets involving scalars, arrays, arrays of class objects, and references.
- `LAMBDA` splits coverage between a lambda capture case and a direct function case.
- `RUN:` matrix covers:
  - `-fopenmp` vs `-fopenmp-simd`
  - PCH + include-PCH path stability
  - `powerpc64le` target/offload vs `i386` target/offload
- `FileCheck` prefixes `CHECK1/3/8/10` encode architecture-specific IR expectations; SIMD mode uses `implicit-check-not="{{__kmpc|__tgt}}"`.

Dependencies/integration role:
- Anchors Clang IR contracts for:
  - emission of offload entry points `__omp_offloading_*`
  - packing firstprivate values into target kernel arguments
  - copying scalars/arrays/class objects into private storage inside outlined functions
  - destructor emission for class firstprivates
  - host fallback path through `__tgt_target_kernel` failure
  - nested teams + parallel outlined-function signatures and `__kmpc_*` runtime calls
- Also verifies no OpenMP runtime/offload calls are emitted under `-fopenmp-simd`.

Risks:
- Extremely brittle: line-number-based symbol suffixes, exact IR shape, calling convention, alloca ordering, memcpy style, and runtime ABI details are all asserted.
- Architecture-specific pointer-width and value-casting differences double the maintenance surface.
- Auto-generated assertions (`update_cc_test_checks.py`) reduce manual drift but still tightly couple to current IR.

Study notes:
- This is the highest ABI-sensitive file in the set.
- Key patterns to follow: firstprivate scalar promotion/casting, array element-wise/class copy handling, reference materialization via pointers, and destructor cleanup after outlined region completion.
- Comments describe intended lowering phases even before the `FileCheck` blocks.

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_firstprivate_messages.cpp`
Purpose: diagnostics test for `firstprivate(...)` on `distribute parallel for`, covering parsing, variable eligibility, copy-constructor accessibility, threadprivate conflicts, interaction with other clauses, and mapping warnings for non-trivially-copyable types.

Important symbols/configuration:
- `xxx(int)` specifically checks uninitialized-variable warning when used in `firstprivate`.
- Type set:
  - `S1` incomplete type.
  - `S2`/`S3` copyable but non-trivially-copyable, used for warnings.
  - `S4`/`S5` private copy constructors, used for hard errors.
  - `S6` private default constructor but public copy constructor, used in `lastprivate`+`firstprivate` conflict coverage.
- `h` and namespace `A::x`/`B::x` are `threadprivate`.
- `foomain<I,C>` mirrors `main` to ensure template-instantiated diagnostics.

Dependencies/integration role:
- Verifies parser recovery for malformed `firstprivate` and malformed `allocate(...)` clauses on the same directive.
- Checks semantic rules: names only, no incomplete types, no threadprivate/thread-local variables, no loop iteration variables, and conflicts with `private`/`lastprivate`.
- Warnings about non-trivially-copyable types reflect target-mapping concerns for offload regions.

Risks:
- Combines many rule classes in one file; note counts and wording are easy to disturb.
- Some expectations rely on C++ copy-constructor accessibility and triviality traits, so language semantic changes can ripple into OpenMP diagnostics.

Study notes:
- `firstprivate` on this directive implies both capture semantics and offload mapping concerns.
- The file distinguishes legal cases (`const int`, arrays, statics, references in some contexts) from rejected ones via direct side-by-side examples.
- Good reference for clause-conflict precedence and predetermined-private loop index behavior.
