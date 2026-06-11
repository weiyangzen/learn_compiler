## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_collapse_codegen.cpp`
- Purpose: host-side codegen regression test for `#pragma omp target teams distribute parallel for collapse(...)`, covering template member functions, templated free functions, fixed-size arrays, VLAs, and both 64-bit `powerpc64le` and 32-bit `i386` targets.
- Configuration: split by `CK1` and `CK2`; each mode is compiled directly and through PCH. `-fopenmp-simd` runs assert that no OpenMP/offload runtime calls appear, while `-fopenmp` runs are checked with `FileCheck` prefixes `CHECK1/3/9/11`.
- Important symbols: `SS<T,X,Y>::foo`, `teams_template_struct`, `tmain<T,n,m>`, `main`, and the generated offload entrypoints such as `__omp_offloading_*`, `.omp_outlined`, `.omp_outlined.omp_outlined`.
- Dependencies visible in checks: Clang offload runtime entry `__tgt_target_kernel`; OpenMP runtime scheduling/launch helpers `__kmpc_fork_teams`, `__kmpc_fork_call`, `__kmpc_for_static_init_4`, `__kmpc_for_static_init_8`, `__kmpc_for_static_fini`; LLVM stack/VLA helpers `llvm.stacksave`, `llvm.stackrestore`, `llvm.memcpy`.
- Integration role: verifies how Clang lowers collapsed loop nests into a flattened induction variable, reconstructs original `i/j`, builds `__tgt_kernel_arguments`, emits fallback host execution when offload fails, and adjusts ABI details for pointer width and VLA shape.
- Risks: very brittle to harmless IR changes because checks pin exact allocas, alignments, loop bounds, and line-derived offload symbol suffixes; also sensitive to OpenMP runtime ABI changes and to how VLA extents are materialized on 32-bit vs 64-bit targets.
- Study notes: the core pattern is `target` launch on host, then `fork_teams`, then an outer static-scheduled combined iteration range, then an inner `fork_call` for parallel worksharing. `collapse(2)` is implemented by flattening to a single trip count (`X*Y` or `n*m`) and recovering indices via divide/remainder.

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_collapse_messages.cpp`
- Purpose: semantic/diagnostic coverage for malformed or invalid `collapse` clauses on `target teams distribute parallel for`.
- Configuration: run under default C++, C++98, and C++11, and under both `-fopenmp` and `-fopenmp-simd`; diagnostics are encoded inline with `expected-error`, `expected-warning`, and `expected-note`.
- Important symbols: template `tmain<T,S,N,ST>`, helper `foobool`, forward-declared `S1`, and `main`; these provide dependent expressions, type/value confusion, and instantiation-triggered diagnostics.
- Dependencies visible in source: front-end parsing and Sema only; no runtime/codegen expectations. The test exercises constant-expression evaluation, template substitution, loop-shape validation, and pragma parser recovery.
- Integration role: ensures Clang rejects missing parentheses, empty clauses, non-ICE expressions, non-positive values, duplicate `collapse` clauses, type names used as values, malformed assignments, and mismatches between requested collapsed depth and actual loop nesting.
- Risks: diagnostic wording and note placement are tightly asserted, so parser recovery or Sema phrasing changes will break the test even if behavior remains correct. Template-instantiation notes are also easy to destabilize.
- Study notes: two recurring invariants are checked repeatedly: the `collapse` argument must be a strictly positive integral constant expression, and the statement immediately following the directive must provide exactly as many perfectly nested `for` loops as requested.

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_copyin_codegen.cpp`
- Purpose: codegen regression test for `copyin` on `target teams distribute parallel for`, especially with `threadprivate` globals and lambda captures.
- Configuration: base mode uses `CHECK` with both direct compile and PCH on `powerpc64le` and `i386`; `LAMBDA` adds C++11 lambda coverage with separate `CHECK9`; `-fopenmp-simd` variants confirm absence of runtime/offload calls.
- Important symbols: global `int x` marked `#pragma omp threadprivate(x)`, template `tmain<T>()`, `main`, and lambda call operators such as `"_ZZ4mainENK3$_0clEv"` and nested lambda helpers in the IR checks.
- Dependencies visible in checks: TLS access via `llvm.threadlocal.address.p0` and wrapper `_ZTW1x`; offload/runtime entrypoints `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_fork_call`, `__kmpc_for_static_init_4`, `__kmpc_for_static_fini`.
- Integration role: validates that `copyin(x)` is lowered by reading the host threadprivate instance, packaging it as a scalar kernel argument, and threading it through outlined team/parallel functions; also checks that ordinary local arrays are separately mapped and that lambda captures survive outlining.
- Risks: highly IR-shape-sensitive, especially around TLS materialization, argument packing order, lambda closure layout, and pointer-size differences between 64-bit and 32-bit targets.
- Study notes: unlike array mapping, `copyin` here copies the current host TLS value of `x` into the outlined region as an explicit argument. The outlined bodies then treat `x` as a by-reference scalar parameter while loop indices remain OpenMP-scheduled locals.

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_copyin_messages.cpp`
- Purpose: semantic/diagnostic test for the `copyin` clause on `target teams distribute parallel for`.
- Configuration: compiled with `-fopenmp` and `-fopenmp-simd`, using inline expected diagnostics and `-ferror-limit 100` to keep all failures visible.
- Important symbols: threadprivate globals `h`, `k`, `l`, `m`, namespace `A::x`, alias `B::x`, template `ST<T>::s`, and classes `S2`..`S5` crafted to test assignment accessibility and copy semantics.
- Dependencies visible in source: Sema checks for threadprivate eligibility, variable-name parsing, class assignment accessibility, namespace lookup, and value-vs-type discrimination.
- Integration role: ensures Clang enforces `copyin` syntax and semantics: variables only, must be `threadprivate`, and assignment used for copy must be accessible. It also catches invalid expressions, incomplete type names, and non-threadprivate statics/template statics.
- Risks: wording for access-control diagnostics and threadprivate enforcement is user-facing and tightly matched; changes in lookup or overload note formatting can cause churn.
- Study notes: the key rule being exercised is that `copyin` is about copying master-thread values of existing `threadprivate` objects into worker threads, so plain locals, arbitrary expressions, and non-threadprivate statics are rejected even if otherwise assignable.

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_default_messages.cpp`
- Purpose: semantic/diagnostic coverage for the `default(...)` clause on `target teams distribute parallel for`, including OpenMP 5.0 vs 5.1 behavior.
- Configuration: run four ways: OpenMP 5.1 via `-DOMP51` under `-fopenmp` and `-fopenmp-simd`, plus OpenMP 5.0 via `-fopenmp-version=50` for both flags.
- Important symbols: file-scope `static int x`, anonymous-namespace `static int y`, `foo()`, and `main`; these test data-sharing diagnostics under `default(none)`, `default(firstprivate)`, and `default(private)`.
- Dependencies visible in source: pragma parser and data-sharing Sema only; no codegen checks. Conditional compilation distinguishes whether `firstprivate` and `private` are accepted `default` modes.
- Integration role: verifies parser recovery for malformed `default` clauses, duplicate-clause rejection, accepted enumerators (`none/shared/private/firstprivate`), and enforcement that variables must be explicitly annotated when `default` requests that behavior.
- Risks: test is version-sensitive by design; any standards-mode gating changes or wording updates for “explicitly specified data sharing attributes” will affect expectations.
- Study notes: `default(none)` is the baseline rule already familiar from other OpenMP directives, while the `OMP51` block specifically checks the newer acceptance and enforcement of `default(firstprivate)` and `default(private)` for this combined directive.
