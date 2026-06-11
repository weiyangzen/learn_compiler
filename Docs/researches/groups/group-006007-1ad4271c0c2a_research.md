## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_shared_messages.cpp`
- Purpose: negative/positive semantic test for `shared(...)` on `#pragma omp teams distribute parallel for simd` under both `-fopenmp` and `-fopenmp-simd`, always nested under `target`.
- Important symbols: forward-declared `S1`/`extern S1 a` exercise incomplete-type diagnostics; `S2`/`S3` differentiate const objects with and without mutable state; `S4`/`S5` probe constructor accessibility; `h` and `A::x` are `threadprivate`; `j` is a reference alias to `i`.
- Configuration/dependencies: relies on `-verify` comments and `-Wuninitialized`; no runtime checks, only parser/semantic diagnostics from Clang OpenMP front-end.
- Integration role: validates clause parsing (`shared`, missing parens, empty lists), list-item classification, conflicts with `private`/`firstprivate`, and rejection of thread-local/threadprivate variables on the combined `teams distribute parallel for simd` directive.
- Risks: highly coupled to exact diagnostic wording/counts; semantic expectations depend on Clang’s OpenMP data-sharing rules for combined directives.
- Study notes: successful cases show that plain locals, references, const arrays, and user-defined objects can still be named in `shared` when not excluded by stronger rules; errors center on non-variables, incomplete types, and prior privatization.

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_simdlen_messages.cpp`
- Purpose: diagnostic coverage for the `safelen(...)` clause on `teams distribute parallel for simd`, despite the filename mentioning `simdlen`; both template and non-template paths are exercised.
- Important symbols: `tmain<T,S,N,ST>` uses template parameters to force constant-expression evaluation, positivity checks, duplicate-clause errors, and instantiation notes; `foobool` is used to create non-ICE expressions.
- Configuration/dependencies: multiple `RUN:` lines span default, C++98, and C++11 modes, plus `-fopenmp` and `-fopenmp-simd`; `-verify` assertions encode parser and semantic expectations.
- Integration role: ensures Clang enforces `safelen` syntax, integral constant expression requirements, positivity, and single-occurrence rules on this combined directive.
- Risks: easy to misread because filename says `simdlen` while test body targets `safelen`; version-independent assumptions about ICE diagnostics may be brittle across language-mode changes.
- Study notes: template instantiations with `N=-1`/`ST=-2` deliberately create deferred failures; extra-token warnings (`safelen(1))`) verify pragma token recovery.

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_thread_limit_messages.cpp`
- Purpose: parser/semantic test for `thread_limit(...)` on `teams distribute parallel for simd`.
- Important symbols: template `tmain<T,C>` checks acceptance of integral NTTP `C` and rejection of type name `T`; locals `a`, `z`, and ternary expressions probe type checking and positivity.
- Configuration/dependencies: C++11-only in both `-fopenmp` and `-fopenmp-simd`; uses `-verify` comments only.
- Integration role: verifies that this combined directive accepts one `thread_limit` clause, requires integral/unscoped-enum expressions, rejects non-positive values, and emits “extra tokens ignored” on malformed trailing `)`.
- Risks: uses unsigned wraparound example `-10u` as accepted input, which is intentional but subtle and could confuse future maintainers.
- Study notes: this file differs from the non-simd sibling mainly in directive spelling and exact warning text naming `teams distribute parallel for simd`.

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_thread_limit_messages.cpp`
- Purpose: same `thread_limit(...)` diagnostic matrix as above, but for `#pragma omp teams distribute parallel for` without `simd`.
- Important symbols: identical template scaffold `tmain<T,C>` and main-function cases make this a near-paired regression file against the simd variant.
- Configuration/dependencies: C++11 with `-fopenmp` and `-fopenmp-simd`; all checks are `-verify` diagnostics.
- Integration role: guards directive-specific wording and semantics for the non-simd combined construct, especially duplicate-clause rejection and expression-type validation.
- Risks: near-duplication with the simd version means semantic drift between the two files is possible if one is updated without the other.
- Study notes: useful for comparing diagnostic strings that mention `'#pragma omp teams distribute parallel for'` versus the simd form.

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_private_codegen.cpp`
- Purpose: codegen regression test for `private(...)` on `teams distribute`, including target offload lowering, object construction/destruction, and lambda capture paths.
- Important symbols/configuration: `St` and template `S<T>` provide non-trivial constructors, copy ctor with default arg, conversion operator, and destructor; globals `g`, `g1`, `test`, `s_arr`, `var`, `t_var`; `LAMBDA` mode switches to a lambda-wrapped test; `CHECK1` targets PPC64LE, `CHECK3` i386, `CHECK9` lambda codegen.
- Dependencies: depends on `clang_cc1 -emit-llvm`, PCH replay, FileCheck, and OpenMP offload/runtime symbols such as `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_for_static_init_4`, and generated outlined functions.
- Integration role: verifies ABI-relevant lowering of private scalars, arrays, objects, and references into outlined/team functions; confirms ctor loops for private arrays, destructor cleanup, local copies for references, and no `__kmpc`/`__tgt` calls in `-fopenmp-simd` mode.
- Risks: very brittle to IR shape, line numbers in generated offload symbol names, datalayout differences between 32/64-bit targets, and optimizer-independent codegen details.
- Study notes: the check lines show how `private(var)` for a reference becomes a private pointee object plus temporary pointer storage, and how lambdas preserve captured references while still privatizing local copies inside the outlined region.

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_private_messages.cpp`
- Purpose: semantic diagnostic test for `private(...)` on `#pragma omp teams distribute`.
- Important symbols: `omp_default_mem_alloc` drives malformed `allocate(...)` parsing on the same directive; `S1` incomplete type, `S2::S2s` predetermined shared static member, const objects/arrays (`b`, `c`, `ca`, `da`), inaccessible constructors in `S4`/`S5`, `threadprivate` variable `h`, and reference `j`.
- Configuration/dependencies: `-verify` under `-fopenmp` and `-fopenmp-simd`; no IR/runtime checks.
- Integration role: covers clause syntax recovery, invalid list items, const/private restrictions, conflict with predetermined sharing, constructor accessibility for privatization copies, threadprivate rejection, and interaction with sibling clauses (`shared`, `firstprivate`, `reduction`).
- Risks: many diagnostics are order-sensitive on a single pragma line, especially the intentionally malformed `allocate` sequence.
- Study notes: `ba` is allowed because `S2` contains a mutable field, while `ca`/`da` fail; nested `teams distribute private(i)` inside outer `distribute private(i)` shows same-name privatization is acceptable across distinct regions.

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_reduction_codegen.cpp`
- Purpose: codegen regression test for `reduction(+:...)` on `teams distribute`, including offload entry-point signatures, per-team privatization, reduction combiner generation, and lambda/nested-lambda behavior.
- Important symbols/configuration: template `tmain<T>` reduces `t_var`; `main` reduces static `sivar`; `LAMBDA` mode introduces nested lambdas mutating the reduction variable; `CHECK1`/`CHECK3` verify 64-bit vs 32-bit lowering and `CHECK9` lambda lowering.
- Dependencies: `clang_cc1 -emit-llvm`, PCH replay, FileCheck, OpenMP runtime calls `__kmpc_fork_teams`, `__kmpc_for_static_init_4`, `__kmpc_reduce`, `__kmpc_end_reduce`, plus `atomicrmw add` fastpath and generated reduction combiner functions.
- Integration role: confirms that reduction variables are passed into offload outlined functions, copied to local private accumulators, merged with runtime reduction protocol, and represented with target-dependent storage widths in kernel argument arrays.
- Risks: very sensitive to runtime ABI details, especially reduction list layout, combiner symbol naming, pointer width, and whether runtime chooses critical vs atomic reduction cases.
- Study notes: `-fopenmp-simd` runs assert absence of `__kmpc`/`__tgt`, showing this test also guards the boundary between full OpenMP offload lowering and SIMD-only parsing.

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_reduction_messages.cpp`
- Purpose: exhaustive diagnostic matrix for `reduction(...)` on `teams distribute`, spanning OpenMP 4.5, 5.1, 5.2, and 6.0 semantics plus C++98/C++11 modes.
- Important symbols: large type zoo (`S1`–`S6`) probes incomplete types, private operators, arithmetic-type requirements for `min/max`, inaccessible constructors, missing assignment, and overloaded operator availability; `h`/`B::x` are threadprivate; template `tmain<T>` duplicates cases for `int` and `float`; `omp_default_mem_alloc` is used in malformed `allocate` syntax.
- Configuration/dependencies: `-verify=expected,omp45/51/52/60` with version-specific diagnostics, especially minus-reduction deprecation and `task` modifier rules.
- Integration role: validates parser recovery, reduction-identifier legality, list-item restrictions, const/reference alias rules, duplicate appearances, same-object-in-all-threads constraints, and OpenMP-version deltas.
- Risks: one of the most brittle styles of Clang test because it depends on exact diagnostic text, exact counts, and version-conditional behavior across many language modes.
- Study notes: this file is valuable for understanding OpenMP reduction semantics around references and aliases (`j`, `p`, `q`, `r`), where the key rule is object identity across threads rather than just type correctness.

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_shared_messages.cpp`
- Purpose: semantic test for `shared(...)` on plain `teams distribute`, mirroring the parallel-for-simd variant but targeting the simpler combined directive.
- Important symbols: same scaffolding as the simd/parallel-for version: incomplete `S1`, const objects/arrays, user-defined types `S4`/`S5`, threadprivate `h` and namespace alias `B::x`, local `i`, and reference `j`.
- Configuration/dependencies: `-verify` with `-fopenmp` and `-fopenmp-simd`; diagnostics only.
- Integration role: checks parser errors, valid variable naming, incomplete-type rejection, threadprivate rejection, and conflicts with `private`/`firstprivate` on `teams distribute`.
- Risks: duplicated intent across multiple sibling files makes inconsistencies easy; trailing duplicate `shared(i)` / `shared(j)` success cases at file end rely on exact no-diagnostic behavior.
- Study notes: compared with `private`/`reduction`, `shared` is permissive for const objects and arrays; the main semantic exclusions are non-variables, incomplete types, and variables already forced into a private-like data-sharing class.

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_aligned_messages.cpp`
- Purpose: parser/semantic test for `aligned(...)` on `teams distribute simd`, mixing syntax edge cases, nested-name parsing, ICE checking, pointer/reference category checking, and template-instantiation failures.
- Important symbols: `B::ib`, `B::bfoo`, namespace `X::x`, global `z`, constants `C1/C2`, template `test_template<L,T,N>`, `test_warn<LEN>`, incomplete `S1`, and templated `foomain<I,C>` that deliberately instantiates with `I=int*`.
- Configuration/dependencies: `-verify` under C++11 for `-fopenmp` and `-fopenmp-simd`; autogenerated check-note header is present but this file is diagnostic-focused.
- Integration role: ensures `aligned` list items are restricted to arrays/pointers/references-to-arrays-or-pointers, alignment expressions are positive integral constant expressions, and parser disambiguates `:` vs `::`.
- Risks: several cases are intentionally subtle, such as using type parameter `I=int*` so `argc` behaves like a pointer, and warnings for non-power-of-two alignment rather than hard errors.
- Study notes: especially useful for studying Clang’s clause parser recovery around `aligned(B::ib:B:bfoo())` and for seeing when invalid alignment values are downgraded to warnings versus rejected.

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_simd_ast_print.cpp`
- Purpose: AST printer regression for `#pragma omp teams distribute simd`, ensuring pretty-printed OpenMP clauses round-trip correctly across OpenMP 4.5, 5.0, and 5.1 feature sets.
- Important symbols/configuration: template bases `S7<T>`/`S8` exercise dependent-member spellings (`a`, `this->a`, `T::a`, `S7<S>::a`); `tmain<T,N>` and `main` cover clause combinations such as `private`, `firstprivate`, `shared`, `reduction`, `num_teams`, `thread_limit`, `simdlen`, `safelen`, `aligned`, `if(simd:...)`, `nontemporal`, and `order(...)`.
- Dependencies: uses `clang_cc1 -ast-print`, PCH replay, and `FileCheck` prefixes `OMP45`, `OMP50`, `OMP51`; no IR/runtime dependence.
- Integration role: guards source-to-AST-to-printed-source fidelity for OpenMP clause formatting, dependent-name canonicalization, and version-gated syntax differences like `if(simd: ...)` and `order(unconstrained: concurrent)`.
- Risks: AST printer tests are fragile to formatting changes even when semantics are unchanged; dependent-member printing (`private(this->S::a)`) is especially syntax-sensitive.
- Study notes: this file is a good reference for how Clang normalizes clause spelling in printed output, including removal of extra commas and canonical spacing around clause arguments.
