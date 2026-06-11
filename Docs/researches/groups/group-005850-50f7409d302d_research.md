## `sources/llvm-project/clang/test/OpenMP/distribute_codegen.cpp`
- Purpose: regression test for Clang OpenMP `distribute` lowering, especially `target` + `teams` + `distribute`, host fallback paths, target-device entry wrappers, and `-fopenmp-simd` behavior that must not emit OpenMP runtime/offload calls.
- Important symbols/configuration: source kernels `without_schedule_clause`, `static_not_chunked`, `static_chunked`, `test_precond`, and template `ftemplate`; check prefixes `CHECK1`, `CHECK3`, `CHECK17`, `CHECK19`; targets are `powerpc64le` and `i386`; both OpenMP 4.5-explicit and default OpenMP modes are exercised; PCH round-trips are included.
- Visible lowering contracts:
  - Host code builds offload argument tables and calls `__tgt_target_kernel`, with fallback to host outlined functions on nonzero return.
  - Team regions are outlined via `__kmpc_fork_teams`.
  - Distributed loop scheduling uses `__kmpc_for_static_init_4` for signed loops and `__kmpc_for_static_init_4u` for unsigned/chunked cases.
  - `test_precond` checks generated precondition guards for noncanonical loop start types (`char`) and loop trip-count materialization.
  - `ftemplate` checks template instantiation plus scalar capture of a chunk expression (`aa`) into the offload context.
- Dependencies: Clang driver test substitutions (`%clang_cc1`, `%t`), LLVM `FileCheck`, generated IR naming conventions from `update_cc_test_checks.py`, and OpenMP runtime ABI entrypoints (`__tgt_*`, `__kmpc_*`).
- Integration role: this is a high-value ABI/lowering test for `CGOpenMPRuntime`/OpenMP codegen. It validates host/device context packing, pointer alignment differences between 64-bit and 32-bit triples, signed vs unsigned loop math, and the “no runtime emission” contract for `-fopenmp-simd`.
- Risks: very brittle to benign IR changes. The checks pin line-derived region IDs, stack layouts, struct field stores, exact loop-normalization arithmetic, intrinsic choice, and target-specific alignment. Any refactor in OpenMP lowering, offload argument ABI, or FileCheck-generated naming can break it without a semantic regression.
- Study notes: focus on the contrast between host entry functions and target-device wrappers, and on how each source loop shape becomes a normalized trip-count space plus reconstructed induction variable.

## `sources/llvm-project/clang/test/OpenMP/distribute_collapse_messages.cpp`
- Purpose: parser/sema negative test for the `collapse` clause on `#pragma omp distribute`.
- Important symbols/configuration: helper `foo`, runtime-valued `foobool`, incomplete type `S1`, template `tmain<T,S,N,ST>`, and `main`; the file runs under plain OpenMP and `-fopenmp-simd`, with both C++98 and C++11 modes.
- Diagnostic coverage visible in the source:
  - missing parentheses or expressions after `collapse`
  - non-constant expressions (`argc`, `foobool(...)`)
  - nonpositive values (`ST`, `-5`, `N`)
  - duplicate `collapse` clauses on one directive
  - non-value/type misuse (`S`, `S1`)
  - malformed expressions and extra trailing tokens
  - mismatch between `collapse(n)` and the number of following loops
  - non-loop statement after the directive
- Dependencies: Clang `-verify` comments drive the test; several expectations are mode-dependent through `#if __cplusplus <= 199711L`.
- Integration role: this protects front-end diagnostics for OpenMP clause parsing and loop-count validation, including template-instantiation paths where dependent arguments become invalid only after substitution.
- Risks: highly coupled to exact diagnostic text/counts and note placement. Even wording improvements, constant-evaluation refactors, or changes in template note emission can fail the test.
- Study notes: the most interesting cases are the template instantiations, because they verify that `collapse` argument validation is deferred/resolved correctly for dependent expressions and that loop-count errors still point back to the clause site.

## `sources/llvm-project/clang/test/OpenMP/distribute_dist_schedule_ast_print.cpp`
- Purpose: AST-print regression test for `dist_schedule(static[, chunk])` on `#pragma omp distribute`, including standalone distribute and `target`/`teams` nesting.
- Important symbols/configuration: `foo`, template `tmain<T, N>`, static variable `a`, and `main`; test runs with `-ast-print`, PCH reuse, plain OpenMP, and `-fopenmp-simd`.
- Visible print contracts:
  - `dist_schedule(static,10)` is normalized to `dist_schedule(static, 10)`.
  - variable chunk arguments (`a`, `b`) are preserved textually.
  - nested directive stacks are reproduced in order: `target`, `teams`, then `distribute`.
  - loop bodies are pretty-printed with normalized spacing.
  - a plain `#pragma omp distribute` without `dist_schedule` is preserved.
- Dependencies: `%clang_cc1 -ast-print`, `FileCheck`, and PCH include/reprint flow.
- Integration role: this guards AST serialization/printing fidelity for OpenMP clauses, useful for parser round-trips and PCH stability rather than runtime semantics.
- Risks: formatting-sensitive. Pretty-printer whitespace, brace/statement formatting, or clause canonicalization changes will trip the checks even if the AST is semantically unchanged.
- Study notes: compare constant chunk arguments versus captured variables to see what the AST printer canonicalizes and what it leaves source-like.

## `sources/llvm-project/clang/test/OpenMP/distribute_dist_schedule_messages.cpp`
- Purpose: negative test for `dist_schedule` clause parsing and semantic validation on `#pragma omp distribute`.
- Important symbols/configuration: helper `foo`, `foobool`, incomplete type `S1`, template `tmain<T, N>`, local uninitialized `z`, and `main`; executed under both `-fopenmp` and `-fopenmp-simd`.
- Diagnostic coverage visible in the source:
  - missing `(` after `dist_schedule`
  - missing/invalid schedule kind where `static` is required
  - missing closing `)` and missing chunk expressions
  - invalid chunk expressions of nonintegral type (`char *`)
  - duplicate `dist_schedule` clauses
  - misuse of type name `S1` as a value
  - assignment expression parsing failures inside the clause
- Dependencies: Clang `-verify` matching, Apple x86_64 target triple, and warning surface `-Wuninitialized`.
- Integration role: this protects the front-end contract that `distribute` currently only accepts `dist_schedule(static[, chunk])`, and that chunk expressions obey normal OpenMP integral-expression rules across template instantiations.
- Risks: exact error wording and multiplicity are pinned. The `argv[1]=2` cases are especially brittle because parser recovery and type-check ordering can change which diagnostics appear first or how many are emitted.
- Study notes: the template body duplicates `main`’s invalid forms, which is useful for distinguishing immediate parse errors from instantiation-time semantic errors.
