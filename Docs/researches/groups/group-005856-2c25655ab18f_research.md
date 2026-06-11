## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_num_threads_messages.cpp`
- Purpose: negative parser/semantic test for `#pragma omp distribute parallel for num_threads(...)` inside `target` + `teams`, exercised under both `-fopenmp` and `-fopenmp-simd` with `-verify`.
- Important symbols: `foo()` is the loop body sink; `foobool(int)` supplies a non-integer-but-convertible expression; forward-declared `S1` and template parameter `S` are used to trigger “not a value” diagnostics; template `tmain<T,S,N>` checks instantiation-time behavior and constant-expression validation for `N`.
- Coverage: malformed syntax (`num_threads` without `(`, empty clause, unmatched parens), duplicate `num_threads` clauses, extra-token warning, non-integral expressions (`char *`), invalid identifiers/types, assignment expressions, and non-positive arguments (`-5`, template `N == -1`).
- Dependencies/configuration: relies on Clang `-verify` comment diagnostics and OpenMP parsing in combined `target/teams/distribute parallel for`; `-Wuninitialized` also matters because `z` is intentionally used in expressions like `argc + z`.
- Integration role: guards the front-end diagnostic contract for `num_threads` on this combined directive, including template instantiation notes from `main()` into `tmain<int,char,3>` and `tmain<int,char,-1>`.
- Risks: diagnostics are intentionally wording-sensitive; parser recovery behavior like “extra tokens ... are ignored” can break if clause parsing changes. The test also couples semantic checks to current treatment of `bool`, pointers, and positivity rules.
- Study notes: this file is useful for understanding how Clang separates syntax errors, type-category checks, and constant-value checks for OpenMP clauses, especially when errors surface only after template substitution.

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_private_codegen.cpp`
- Purpose: codegen regression test for `private(...)` on `distribute parallel for`, verifying host/offload IR shape for both lambda and non-lambda cases, plus templated class/object privatization.
- Important symbols: template `S<T>` with ctor/dtor and conversion operator forces non-trivial private storage; `tmain<T>()` and `main()` create private scalars, arrays, references, statics, and captured variables; `LAMBDA` switches between lambda capture codegen and direct local-variable codegen.
- Configuration: extensive `RUN:` matrix covers `powerpc64le` and `i386`, `-fopenmp` and `-fopenmp-simd`, and PCH/non-PCH flows. `FileCheck` prefixes `CHECK1/3/9/11` distinguish arch and source variant; SIMD-only runs assert absence of `__kmpc`/`__tgt`.
- Dependencies: generated IR must match OpenMP runtime entrypoints such as `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_fork_call`, `__kmpc_for_static_init_4`, and object lifetime code for private copies.
- Integration role: validates that `private` on the combined directive allocates per-thread/per-team temporaries, runs constructors for class/array privates, preserves ref-like semantics via copied pointees, and emits destructor cleanup after loop completion and offload fallback.
- Risks: highly brittle to IR naming, calling conventions, ABI layout differences, and runtime lowering details; even benign refactors in OpenMP lowering or aggregate construction order can require check updates. Duplicate `private` entries (`s_arr`, `var`) are also part of coverage.
- Study notes: the key pattern is two-stage outlining for `teams` then `parallel for`; compare `CHECK9`/`CHECK11` to see 64-bit vs 32-bit pointer-width effects, and compare lambda vs non-lambda branches to see capture materialization.

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_private_messages.cpp`
- Purpose: negative semantic test for `private(...)` and `allocate(...)` clauses on `distribute parallel for`, including class members, references, incomplete types, threadprivate symbols, and constructor accessibility.
- Important symbols: `S4`, `S5`, `S6<T>`, and `S7<T>` are crafted so member access, private constructors, and `this->a`/`T::a` forms exercise current-class-member rules; threadprivate globals `h` and namespace alias `B::x` test forbidden privatization of thread-local storage.
- Coverage: bad syntax for `private`, missing/extra expressions, non-variable expressions, forward declarations (`S1`), array subscripts like `argv[1]`, duplicate private member spellings, invalid `private(s.a)`, forbidden `nowait`, and malformed `allocate(...)` parsing in constructors.
- Dependencies/configuration: runs under both `-fopenmp` and `-fopenmp-simd` with `-verify`; warnings about non-trivially-copyable mapping on target regions are part of expected output.
- Integration role: protects semantic analysis for data-sharing clauses on the combined directive, especially interaction with C++ access control and target mapping assumptions.
- Risks: many diagnostics depend on exact ownership rules for “data member of current class” and on how OpenMP target regions warn about non-trivially-copyable types. Template instantiation notes from `s6 = s6_0`, `s7 = s7_0`, and `foomain<int,char>` are part of the contract.
- Study notes: this file is a good map of what Clang accepts as a privatizable lvalue on combined directives versus what it rejects once the expression refers to another object, a namespace alias, or threadprivate storage.

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_proc_bind_codegen.cpp`
- Purpose: codegen test for `proc_bind(...)` lowering on `distribute parallel for`, specifically ensuring correct OpenMP runtime binding mode is pushed before the nested parallel region executes.
- Important symbols: `tmain<T>()` uses `proc_bind(master)`; `main()` uses `proc_bind(spread)` and `proc_bind(close)` in separate offloaded loops. `struct S` is present but largely incidental in this file.
- Configuration: runs under OpenMP 4.5 semantics (`-fopenmp-version=45`) and default OpenMP, with `powerpc64le` offload target and PCH/non-PCH variants; SIMD-only runs assert no OpenMP runtime/offload calls.
- Dependencies: FileCheck explicitly looks for `__tgt_target_kernel`, `__kmpc_fork_teams`, `__kmpc_fork_call`, and especially `__kmpc_push_proc_bind` with numeric mode codes `4` (`spread`), `3` (`close`), and `2` (`master`).
- Integration role: verifies that the front-end/lowering pipeline preserves `proc_bind` clause semantics through target offload outlining and emits the binding push at the outer outlined loop body before entering the inner `parallel for` worker function.
- Risks: very sensitive to exact placement of `__kmpc_push_proc_bind`, enum value mapping, and outlining structure. Any change in when Clang models the combined directive as nested runtime calls will alter these checks.
- Study notes: the interesting bit is not loop math but runtime sequencing: offload launch -> teams outline -> `push_proc_bind` -> fork parallel workers. This file is the direct companion to the proc-bind diagnostics test.

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_proc_bind_messages.cpp`
- Purpose: parser/semantic diagnostics test for `proc_bind(...)` on `distribute parallel for`, with version-sensitive expectations for OpenMP 5.0 vs 5.1.
- Important symbols: template `tmain<T,S,N>` and non-template `main()` each exercise the same clause forms so behavior is checked both during generic parsing and ordinary instantiation-free compilation.
- Coverage: missing parentheses, empty clause, unmatched parentheses, duplicate `proc_bind` clauses, invalid identifier `x`, and accepted forms `master`, `close`, `spread`. OpenMP 5.1 adds `primary`, reflected in alternate `omp51-error` wording.
- Dependencies/configuration: `RUN:` lines intentionally split `-verify=expected,omp50` and `-verify=expected,omp51`, plus `-fopenmp-simd`, to lock down standard-version-specific diagnostics.
- Integration role: ensures Clang’s clause parser and OpenMP version gating stay aligned with spec evolution, especially the accepted keyword set for `proc_bind`.
- Risks: fragile to diagnostic text and spec terminology changes; if internal normalization from `master` to `primary` changes, several expectations would move together.
- Study notes: compare this with the codegen companion: this file proves accepted spellings and duplicate-clause rejection, while the other file proves the accepted spellings lower to distinct runtime bind modes.

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_reduction_codegen.cpp`
- Purpose: host/offload codegen regression test for `reduction(+:r)` on `distribute parallel for` in both `main()` and templated `tmain(T &r)`.
- Important symbols: `tmain(T &r)` maps `r` `tofrom` into a target region and reduces over it; `main()` performs the same pattern with `int r`. The loop body is intentionally minimal so the reduction lowering dominates the IR.
- Configuration: broad matrix over OpenMP 4.5 and default version, 64-bit and 32-bit targets, PCH/non-PCH, and `-fopenmp-simd` runs that assert absence of runtime/offload calls.
- Dependencies: FileCheck only locks the essential structure: `__tgt_target_kernel` for offload launch, `__kmpc_fork_teams`, nested `__kmpc_fork_call`, and reduction runtime calls `__kmpc_reduce_nowait` / `__kmpc_end_reduce_nowait`.
- Integration role: confirms that the combined `target` + `teams` + `distribute parallel for reduction` lowering creates the expected nested offload/teams/parallel structure and emits runtime reduction handling in the innermost worker region.
- Risks: less brittle than the private-codegen test because checks are structural, but still tied to current runtime API selection (`reduce_nowait`) and outlining depth.
- Study notes: this is the simplest reduction codegen specimen in the set; use it to understand the canonical lowering path before reading the much denser reduction diagnostics coverage.

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_reduction_messages.cpp`
- Purpose: exhaustive diagnostics test for `reduction(...)` on `distribute parallel for`, spanning OpenMP 4.5, 5.0, 5.2, and 6.0, plus C++98/C++11 and `-fopenmp-simd`.
- Important symbols: `xxx()` checks uninitialized-variable warnings on reduction items; `foobar(int &)` is a valid reference reduction case; classes `S2`..`S6`, forward-declared `S1`, threadprivate `h`, aliases `p/j/q/r`, arrays, const objects, and static members are all designed to trigger distinct semantic failures.
- Coverage: malformed syntax, missing `:`, invalid reduction identifiers, OpenMP-version-specific deprecation of `-` reductions, incomplete types, const-qualified variables, shared/static/threadprivate objects, inaccessible operators/constructors, non-arithmetic `min/max`, invalid operands like `^` on `float`, duplicate reduction items, and reference aliases that do not denote the same object in all threads.
- Dependencies/configuration: `RUN:` matrix is large because wording and legality differ by standard version; `omp45/50/52/60` expectation tags capture those deltas. Target/teams nesting is included for most cases, so mapping/trivially-copyable warnings also surface.
- Integration role: this is a front-end conformance net for reduction clause analysis on the combined directive, covering parser recovery, overload resolution, type traits, access control, data-sharing rules, and version gating.
- Risks: extremely sensitive to diagnostic text, overload-resolution notes, and spec churn. It also mixes warnings and errors from OpenMP analysis, C++ semantic analysis, and target mapping, so unrelated front-end changes can shift expectations.
- Study notes: read this by category rather than top-to-bottom: syntax recovery first, then identifier/operator legality, then object-category restrictions, then alias/reference consistency rules. It is effectively the semantic specification for this clause in test form.
