## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_schedule_messages.cpp`
Purpose: negative-semantic test for `#pragma omp target teams distribute parallel for schedule(...)` parsing and diagnostics under both `-fopenmp` and `-fopenmp-simd`, with `-verify` enforcing exact error/warning text.

Important symbols/configuration:
- `// RUN:` lines invoke `%clang_cc1 -verify` with OpenMP enabled and `-Wuninitialized`.
- `foobool(int)` supplies non-constant / boolean schedule chunk expressions.
- `template <class T, typename S, int N, int ST> T tmain(...)` drives template-instantiation-dependent diagnostics, especially for non-positive chunk sizes via `N`/`ST`.
- Forward-declared `struct S1` and template parameter `S` are used to trigger “does not refer to a value” errors.

Dependencies:
- Depends on Clang’s `-verify` comment protocol (`expected-error`, `expected-warning`, `expected-note`).
- Exercises OpenMP clause parsing/semantic analysis for `schedule` kinds, chunk expressions, duplicate clauses, and malformed pragma syntax.

Integration role:
- Guards frontend diagnostics for combined `target teams distribute parallel for` schedule clauses.
- Covers both direct and template-instantiated paths, which helps prevent regressions in dependent-expression handling.

Risks:
- Diagnostic text is intentionally brittle; wording changes in parser/Sema will break the test.
- Some cases stack multiple expected diagnostics on a single pragma, so parser recovery changes may shift counts/locations.
- The `-fopenmp-simd` run implies this diagnostic surface must stay aligned across OpenMP modes.

Study notes:
- Validates missing `(`, empty clause, unknown schedule kind, missing `)`, illegal chunk on `runtime`, non-positive chunk sizes, duplicate `schedule` clauses, non-value names, and wrong expression types.
- Includes one malformed directive where parsing fails badly enough that Clang diagnoses the following statement as “must be a for loop,” testing recovery, not just clause checking.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_shared_messages.cpp`
Purpose: diagnostic test for `shared(...)` on `target teams distribute parallel for`, focusing on syntactic validity, allowed variable forms, and interactions with threadprivate/private/firstprivate state.

Important symbols/configuration:
- `// RUN:` lines again use `%clang_cc1 -verify` under `-fopenmp` and `-fopenmp-simd`.
- Types `S2`/`S3`/`S4`/`S5` and globals `a`, `b`, `ba`, `c`, `ca`, `f` provide a mix of const objects, arrays, externs, and class types.
- `S3 h` and `A::x` are marked `#pragma omp threadprivate(...)`; `B::x` re-exports the latter via `using`.
- `int &j = i;` checks reference variables in `shared`.

Dependencies:
- Relies on OpenMP data-sharing semantics in Clang Sema.
- Uses `expected-note` on `threadprivate`, `private`, and `firstprivate` origins to verify cross-clause conflict reporting.

Integration role:
- Serves as a regression suite for legality checks on `shared` lists within a combined target/teams/distribute/parallel-for directive.
- Verifies that accepted forms include scalars, arrays, const globals, and class objects where permitted.

Risks:
- Coverage is diagnostic-heavy and sensitive to exact note attachment points.
- The test assumes specific conflict precedence, e.g. `private(i), shared(i)` and `firstprivate(i), shared(i)`.
- It does not validate runtime behavior; only compile-time acceptance/rejection is covered.

Study notes:
- Rejected forms include missing parentheses, empty lists, non-variable expressions, array subscripts, and type names like `S1`.
- Explicitly checks that threadprivate/thread-local variables cannot be listed as `shared`.
- Shows that `shared(i)` and `shared(j)` are accepted in simple cases, including a reference alias.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_aligned_messages.cpp`
Purpose: broad diagnostic test for `aligned(...)` on `target teams distribute parallel for simd`, covering parser corner cases, type constraints, positive-integer alignment requirements, template-dependent values, and namespace/class-qualified names.

Important symbols/configuration:
- `// RUN:` uses C++11 mode, `-verify`, and both `-fopenmp` / `-fopenmp-simd`.
- `struct B`, `namespace X`, global `int **z`, and constants `C1/C2` probe qualified names and nested-name parsing.
- `test_aligned_colons(int *&rp)` targets colon handling, alignment expressions, and pointer/reference operand legality.
- `template<int L, class T, class N> test_template(...)` and `template<int LEN> test_warn()` exercise dependent non-positive alignment values.
- `foomain(I argc, C **argv)` mixes dependent types, references, locals, nested `omp parallel`, and non-constant reference `j` as an alignment expression.
- Forward-declared `S1`, classes `S2`-`S5`, and threadprivate `S3 h` probe invalid operand categories.

Dependencies:
- Depends on Clang OpenMP parsing/Sema and `-verify`.
- Also depends on constant-expression rules from C++11 for alignment expressions and reference initialization notes.

Integration role:
- Protects the frontend’s handling of `aligned` in the most feature-rich combined directive variant (`target teams distribute parallel for simd`).
- Combines parser recovery, semantic typing, constexpr checks, template instantiation, and warning paths in one file.

Risks:
- Some expectations hinge on exact parser interpretation of `:` versus `::`; parser refactors can change recovery wording.
- Warning expectations for non-power-of-two alignment and error expectations for non-positive values are easy to regress if validation order changes.
- There is a visible `FIXME` questioning one case, signaling known ambiguity in current behavior.

Study notes:
- Accepted baseline cases include pointer variables and default `aligned(f)` without explicit alignment.
- Rejected operand categories include plain integers, class objects, threadprivate non-pointers, type names, and subscript expressions where a variable name is required.
- Distinguishes two classes of alignment issues: invalid list item type versus invalid alignment expression.
- Template instantiations in `main` intentionally trigger negative and zero alignment diagnostics.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_ast_print.cpp`
Purpose: AST-printing regression test for the canonical pretty-printed form of `#pragma omp target teams distribute parallel for simd` constructs across OpenMP 5.0 and 5.1, including PCH round-trips.

Important symbols/configuration:
- `// RUN:` matrix covers `-ast-print`, `-emit-pch`/`-include-pch`, `-verify`, both `-fopenmp` and `-fopenmp-simd`, and OpenMP version toggling via `-fopenmp-version=50` or `-DOMP51`.
- `// CHECK:` / `OMP50` / `OMP51` lines verify exact pretty-printed pragma spelling.
- OpenMP allocator handles (`omp_pteam_mem_alloc`, etc.) are declared locally to support `allocate(...)` and `uses_allocators(...)` clauses.
- `struct S`, template base `S7<T>`, derived `S8`, template function `tmain`, and `main` cover member access forms (`a`, `this->a`, `T::a`, `S7<S>::a`), clause normalization, reductions, `aligned`, `simdlen`, `safelen`, `num_teams`, `thread_limit`, and version-specific `order(...)`.

Dependencies:
- Depends on Clang AST pretty-printer stability, `FileCheck`, and PCH serialization preserving OpenMP AST nodes.
- Uses C++ templates/inheritance to ensure printed member references are canonicalized correctly.

Integration role:
- Confirms not only that parsing succeeds (`expected-no-diagnostics`) but that Clang reprints pragmas in a normalized, semantically faithful form.
- Cross-checks versioned syntax differences: OpenMP 5.0 `order(concurrent)` vs 5.1 `order(reproducible: concurrent)`.

Risks:
- Highly sensitive to pretty-printer formatting: whitespace, qualifier spelling, and canonical member paths.
- PCH runs mean serialization changes can fail this test even if direct parsing still works.
- The file mixes many clause kinds, so a printer change in one clause can break several checks.

Study notes:
- The printer canonicalizes some member references to `this->...` forms in checks, even when source used shorter names.
- Multiple near-duplicate constructs exist in templates and non-templates to ensure consistent printing across instantiated and non-instantiated contexts.
- This file is about AST output shape, not diagnostics or runtime correctness.
