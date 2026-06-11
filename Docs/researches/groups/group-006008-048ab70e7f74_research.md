## `sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_collapse_codegen.cpp`

- Purpose: IR/codegen regression test for `#pragma omp target` + `#pragma omp teams distribute simd collapse(2)`, checking both full OpenMP offload lowering and `-fopenmp-simd` lowering.
- Important symbols/config:
  - `CK1` covers `SS<T, X, Y>::foo()` and `teams_template_struct()`, using a fixed-size 2D member array.
  - `CK2` covers `tmain<T, n, m>()` and `main()`, including a VLA case (`int a[n][m]`).
  - `RUN:` lines exercise `powerpc64le` and `i386`, plus PCH round-trips and `-fopenmp` vs `-fopenmp-simd`.
  - `CHECK1/3/5/7/9/11/13/15` encode expected IR for each mode/target pair.
- Dependencies visible in the file:
  - Clang test harness: `%clang_cc1`, `FileCheck`, `-verify`.
  - OpenMP/offload ABI symbols expected in IR: `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_for_static_init_4`, `__kmpc_for_static_init_8`, `__kmpc_for_static_fini`.
  - Generated globals/metadata such as `.offload_sizes`, `.offload_maptypes`, `__TGT_KERNEL_ARGUMENTS`, `llvm.access.group`, `llvm.loop`.
- Integration role:
  - Verifies collapse lowering linearizes nested loops into a single induction variable, then reconstructs `i`/`j` via division and remainder.
  - Checks host fallback outlined functions are emitted when target launch fails.
  - Confirms array mapping ABI for fixed-size arrays and VLAs, including size computation and captured bounds in kernel arguments.
  - Confirms `-fopenmp-simd` does not emit target offload runtime calls and instead lowers to local SIMD-style loop IR.
- Risks:
  - Very brittle to benign IR reshaping, ABI packing changes, alignment differences, or runtime entrypoint evolution.
  - Hard-coded trip counts like `56088` and `19` tie the test to current collapse math and loop normalization details.
  - Generated assertions are large; maintenance cost is high when codegen changes intentionally.
- Study notes:
  - Good reference for how Clang lowers collapsed OpenMP loops: one flat IV, `div`/`mul`/`sub` to recover original indices.
  - The VLA path is the most ABI-relevant part: dynamic extents are captured, mapped, and used in pointer arithmetic on the outlined function side.
  - Comparing `CHECK9/11` against `CHECK13/15` isolates the difference between offload-capable OpenMP and simd-only lowering.

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_collapse_messages.cpp`

- Purpose: parser and semantic diagnostics test for the `collapse` clause on `#pragma omp teams distribute simd`, under both `-fopenmp` and `-fopenmp-simd`.
- Important symbols/config:
  - `foo()`, `foobool(int)`, forward-declared `struct S1`, and template `tmain<T, S, N, ST>()`.
  - `RUN:` lines cover default C++, C++98, and C++11 because some constant-expression diagnostics differ by language mode.
  - `expected-error`, `expected-warning`, and `expected-note` annotations are the test oracle.
- Dependencies visible in the file:
  - Clang `-verify` diagnostics infrastructure.
  - OpenMP pragma parsing/semantic analysis for `target`, `teams distribute simd`, and `collapse`.
  - Template instantiation notes are part of the expected behavior.
- Integration role:
  - Exercises malformed syntax: missing `(`, empty `()`, missing `)`, extra tokens.
  - Exercises semantic checks: integral constant expression requirement, strictly positive value requirement, duplicate `collapse` clauses, and requiring enough nested `for` loops to match the collapse count.
  - Uses both dependent and non-dependent template contexts to ensure diagnostics survive instantiation.
- Risks:
  - Diagnostic wording is intentionally exact; minor text changes in Clang will break the test.
  - Some expectations are duplicated for `-fopenmp` and `-fopenmp-simd`, so behavior drift between the two modes would show up here.
  - Language-version branches mean refactors to constant-expression diagnostics can require multiple updates.
- Study notes:
  - The file is mainly a catalog of negative cases for `collapse`.
  - Useful edge cases: non-value names (`S`, `S1`), non-ICE function calls, negative values, and “expected N loops but found only 1”.
  - The nested `collapse(collapse(...` example is intentionally malformed and also checks template-instantiation note plumbing.

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_default_messages.cpp`

- Purpose: diagnostics test for the `default(...)` clause on `#pragma omp teams distribute simd`, including valid keywords and data-sharing enforcement.
- Important symbols/config:
  - `foo()`, namespace-scope `static int y`, file-scope `static int x`, and `main(int argc, char **argv)`.
  - Only two run modes: `-fopenmp` and `-fopenmp-simd`, both with `-verify`.
- Dependencies visible in the file:
  - Clang OpenMP clause parsing for `default`.
  - Data-sharing diagnostics for `none`, `shared`, `private`, and `firstprivate`.
- Integration role:
  - Checks syntax failures: missing `(`, empty clause, missing `)`, invalid keyword, duplicate `default` clause.
  - Checks semantic enforcement that `default(none)`, `default(private)`, and `default(firstprivate)` require explicit data-sharing attributes for referenced variables like `argc`, `x`, and `y`.
  - Uses both automatic (`argc`) and static-storage (`x`, `y`) variables to ensure coverage across storage classes.
- Risks:
  - Like the collapse-messages test, it is tightly coupled to exact diagnostic text.
  - The distinction between accepted keywords and explicit-sharing follow-up errors is easy to regress if clause handling changes.
- Study notes:
  - This file is a compact reference for `default`-clause validation on combined OpenMP directives.
  - The `x`/`y` cases are useful because they show that static variables are still subject to explicit sharing diagnostics under the tested defaults.

