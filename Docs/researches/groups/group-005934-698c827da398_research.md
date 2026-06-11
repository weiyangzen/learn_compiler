## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_map_messages.cpp`
Purpose: diagnostic coverage for `#pragma omp target parallel for map(...)` parsing and semantic checks across OpenMP 4.5, 5.0, 5.1, and 5.2, under both `-fopenmp` and `-fopenmp-simd`.

Important symbols/configuration: `tmain<T, I>` and `main` mirror each other to exercise template-dependent and concrete cases; helper types `S1`..`S5`, globals `a/b/ba/c/ca/f/h`, and aliases like `from`, `to`, `tofrom`, `always` probe incomplete types, const objects, threadprivate state, array sections, duplicate mappings, and modifier syntax. Version-tagged expectations (`lt50`, `ge50`, `lt51`, `ge51`, `omp52`) encode spec drift, especially addressable-lvalue rules and accepted modifiers.

Dependencies/integration role: depends on Clang’s `-verify` comment checking and OpenMP front-end diagnostics, not runtime behavior. It is part of the parser/sema regression suite for map clause handling on combined target/parallel/for directives.

Risks/study notes: high sensitivity to wording and version-specific behavior; several tests intentionally distinguish pre-5.0 duplicate/section mapping diagnostics from newer behavior. The file is useful as a catalog of accepted map forms, forbidden map types (`delete`, `release` here), modifier grammar, and interactions with threadprivate, references, array sections, and incomplete types.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_messages.cpp`
Purpose: general diagnostic coverage for `target parallel for` outside clause-specific files, especially malformed directive tails, control-flow restrictions, data-sharing defaults, and clause availability by OpenMP version.

Important symbols/configuration: `xxx` checks uninitialized-use analysis inside the region; `pvt` plus `threadprivate` supports `copyin` rejection; `test_ordered()` isolates `ordered`/`order` clause semantics and version gating (`omp45`, `omp50`, `omp51`). `main` intentionally uses labels, `goto`, `break`, `return`, stray tokens, and `default(none)` to validate structural restrictions.

Dependencies/integration role: uses `%clang_cc1 -verify` with `-std=c++11`, `-fopenmp`/`-fopenmp-simd`. It verifies that this combined directive rejects invalid clauses and enforces OpenMP structured-block rules.

Risks/study notes: several expectations are tied to precise parser recovery behavior, such as “extra tokens ... are ignored.” The `order(...)` coverage is especially version-sensitive: unsupported in 4.5, partially constrained in 5.x, and duplicate-clause behavior changes in 5.1.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_misc_messages.c`
Purpose: C-mode catchall for baseline syntax/semantic errors on `target parallel for`, separate from the C++-heavy clause files.

Important symbols/configuration: `test_no_clause`, `test_branch_protected_scope`, `test_invalid_clause`, `test_non_identifiers`, `test_collapse`, `test_private`, `test_lastprivate`, `test_firstprivate`, and `test_loop_messages` each isolate one family of checks. `collapse` coverage is broad: missing parens, non-ICE values, nonpositive values, insufficient loop nesting, and invalid close nesting with inner `omp for reduction`.

Dependencies/integration role: pure `-fsyntax-only -verify` front-end test for both `-fopenmp` and `-fopenmp-simd`. It validates parser recovery and core sema rules in C, complementing the C++ files.

Risks/study notes: this file mixes directive parsing with structured-block legality and loop canonical-form checks, so failures may stem from different subsystems. The collapse section is a good reference for how Clang reports both clause errors and downstream “expected N for loops” errors from the same directive.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_nowait_messages.cpp`
Purpose: versioned diagnostics for `nowait` on `target parallel for`, especially the grammar change between OpenMP 5.2-and-earlier and 6.0 parsing.

Important symbols/configuration: `main` feeds malformed `nowait(...)` spellings, combined with `device(-10u)` and arbitrary expressions, under expectation groups `omp-52-and-earlier` and `omp-60-and-later`. The undeclared `S1` use distinguishes “ignored trailing tokens” from real clause parsing.

Dependencies/integration role: triple is fixed to macOS x86_64 but the test is front-end only. It verifies how the parser treats `nowait` as bare modifier-like syntax in older modes versus stricter clause parsing later.

Risks/study notes: this file is almost entirely about parser mode selection, not semantics. Any change to OpenMP 6.0 `nowait` grammar or diagnostic recovery will likely require updating many expectations here.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_num_threads_messages.cpp`
Purpose: semantic and parse coverage for `num_threads(...)` on `target parallel for`.

Important symbols/configuration: `tmain<T, S, N>` exercises template-dependent expressions and constant evaluation; `foobool`, incomplete `S1`, and `argv[1]=2` cases cover type checking, non-values, malformed expressions, duplicate clauses, and strict positivity. `main` duplicates the cases with concrete `int` and adds a deliberately malformed nested `num_threads(tmain<...>` expression to force template-instantiation notes.

Dependencies/integration role: `-verify` only; no runtime. It targets the front-end’s clause parser and semantic checker for integral-expression requirements and duplicate clause rejection.

Risks/study notes: constant-evaluation diagnostics depend on template arguments (`N`) and concrete type substitution. This file is useful if investigating where Clang distinguishes “not a value” from “wrong type” from “nonpositive integer” for clause expressions.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_ordered_messages.cpp`
Purpose: parser and semantic coverage for `ordered` on `target parallel for`, including required loop nest depth and constant-expression rules.

Important symbols/configuration: `tmain<T, S, N, ST>` checks template-dependent ordered counts, non-ICE expressions, duplicates, wrong types, and missing nested loops. `main` repeats the matrix for concrete types and includes a malformed recursive-looking template expression to verify parser recovery plus instantiation notes. The test is run in default, C++98, and C++11 modes.

Dependencies/integration role: pure front-end verification for both `-fopenmp` and `-fopenmp-simd`. It validates both clause parsing and later structural validation that `ordered(n)` requires `n` tightly nested loops.

Risks/study notes: this file couples `ordered` clause validation with loop-count validation, so one directive may intentionally emit multiple diagnostics. C++ mode affects some ICE/type wording, especially around pointer expressions.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_private_messages.cpp`
Purpose: coverage for `private(...)` semantics on `target parallel for`, especially class members, constructors, allocators, threadprivate variables, and template/member access edge cases.

Important symbols/configuration: allocator handles are declared explicitly because `allocate` and `uses_allocators` are part of the tested surface. Classes `S4`..`S7` embed pragmas in constructors/operators to verify `private(a)`, `private(this->a)`, base-member qualification, and invalid `private(s.a)` usage. `foomain` and `main` cover malformed syntax, incomplete types (`S1`/`a`), array subscripts as non-variables, private constructors, threadprivate `h` and `B::x`, and reference/private interactions.

Dependencies/integration role: front-end-only OpenMP semantic test. It checks the private-clause object model, copyability/constructibility requirements, and allocator warnings specific to `target parallel for`.

Risks/study notes: this file is dense with C++ member-access subtleties; many diagnostics rely on whether an expression names a current-class data member versus an arbitrary object member. The allocator warning path is also spec-sensitive because `omp_thread_mem_alloc` is allowed syntactically but warned as unspecified behavior here.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_proc_bind_messages.cpp`
Purpose: focused validation for `proc_bind(...)` clause parsing and allowed enumerators on `target parallel for`.

Important symbols/configuration: version groups `omp50` and `omp51` distinguish `primary` support in 5.1 from 5.0’s `master|close|spread` set. `main` tests missing parens, empty parens, missing close paren, duplicate clauses, invalid identifier `x`, and valid `master`/`spread` cases, including nesting under `#pragma omp parallel proc_bind(close)`.

Dependencies/integration role: minimal parser/sema regression test for one clause. It ensures the directive rejects duplicates and honors version-specific enumerator sets.

Risks/study notes: mostly parser-driven. The file is small but important if `proc_bind` enumerator tables or version gating are changed centrally.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_reduction_messages.cpp`
Purpose: broad semantic coverage for `reduction(...)` on `target parallel for`, across OpenMP 4.5, 5.1, 5.2, and 6.0, including operator validity, data-sharing rules, user-defined operator availability, and allocator interactions.

Important symbols/configuration: allocator handles, `xxx`/`foobar` for uninitialized/reference cases, and a large type zoo `S1`..`S6`, globals `a/b/c/h/k/o`, and template `tmain<T>` drive many sema branches. The tests cover malformed clause grammar, invalid identifiers, const and incomplete types, threadprivate variables, static members, non-arithmetic `min/max`, deprecated `-` reduction in 5.2, duplicate variables, reference aliasing that does not name the same object across threads, and reduction combined with enclosing `parallel` data-sharing attributes.

Dependencies/integration role: this is a major front-end regression suite for reduction analysis on combined target/parallel/for. It depends only on `-verify`, not runtime lowering.

Risks/study notes: expectation groups show real spec evolution, notably OpenMP 6.0 dropping `-` from the built-in identifier list and 5.2 deprecating minus reductions. The file is a strong map of how Clang ties reduction legality to copy construction, assignment, operator lookup, sharing rules, and array-section support.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_reduction_task_codegen.cpp`
Purpose: LLVM IR codegen test for `reduction(task, +: ...)` on `target parallel for`, including scalar plus array-section reductions and nested `task in_reduction`.

Important symbols/configuration: the source is tiny (`main` with one pragma and inner `task`) but the `CHECK1` block is extensive. It verifies offloading entry generation, outlined function structure, task reduction registration via `__kmpc_taskred_modifier_init`, static loop setup, task allocation, private mapping, reduction finalization, scalar combiner/init helpers (`.red_init.`, `.red_comb.`), array reduction init/combiner helpers, and final `__kmpc_reduce_nowait` lowering. The generated VLA-sized byte buffer for `argv[0:10][0:argc]` reduction is central.

Dependencies/integration role: depends on `FileCheck`, OpenMP codegen, LLVM IR emission, and PCH reuse. This is the ABI/lowering-focused counterpart to the semantic reduction tests.

Risks/study notes: very brittle to IR shape and helper naming, though autogenerated assertions reduce some churn. Study this file to understand how Clang models task reductions for array sections: byte-size tracking via threadlocal `reduction_size`, explicit init/combiner callbacks, and private mapping into task payloads.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_schedule_messages.cpp`
Purpose: parse and semantic validation for `schedule(...)` on `target parallel for`.

Important symbols/configuration: `tmain<T, S, N, ST>` and `main` cover missing parens, invalid schedule kinds, malformed chunk syntax, duplicate clauses, positivity checks for chunk sizes, non-values (`S`, `S1`), wrong types (`argv[1]=2`), and template-dependent chunk expressions. Valid cases include `guided`, `dynamic`, `static`, `auto`, and expressions like `1 + z`.

Dependencies/integration role: front-end-only test under `-verify` for both OpenMP modes. It targets schedule-clause parsing plus semantic checks on chunk expressions.

Risks/study notes: parser recovery is intentionally stressed; some directives produce both schedule-kind diagnostics and generic missing-`)` diagnostics. The template cases are useful for tracing when a dependent expression becomes a nonpositive chunk after instantiation.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_aligned_messages.cpp`
Purpose: diagnostics for `aligned(...)` on `target parallel for simd`, emphasizing C++ name lookup, clause argument kinds, alignment constant-expression rules, and template-instantiated values.

Important symbols/configuration: `test_aligned_colons` probes colon parsing vs `::`, static member references (`B::ib`, `B::bfoo`), namespace qualification, and non-power-of-two warnings. `test_template` and `test_warn` drive template-instantiated negative/zero alignment values. `foomain` and `main` cover malformed syntax, non-pointer/non-array arguments, incomplete `S1`, threadprivate `h`, and non-constant alignment expressions through reference `j`.

Dependencies/integration role: front-end diagnostic suite for the SIMD-specific aligned clause on the combined directive, run in C++11 mode for both `-fopenmp` and `-fopenmp-simd`.

Risks/study notes: many expectations depend on C++ parser disambiguation around `:` vs `::`. This file is a good reference for the exact distinction between “expected variable name,” “wrong aligned subject type,” “non-ICE alignment,” and “alignment not power of 2.”

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_ast_print.cpp`
Purpose: AST-printer normalization test for `target parallel for simd` clauses across OpenMP 4.5, 5.0, 5.1, and 5.2, with both normal compilation and PCH round-trips.

Important symbols/configuration: `S7`/`S8` exercise member-name canonicalization in printed `private(...)` clauses. `tmain<T, N>` and `main` cover a wide spread of clauses: `schedule`, `default`, `linear`, `allocate`, `first/lastprivate`, `collapse`, `ordered`, `if(target:/parallel:/simd:)`, `num_threads`, `proc_bind`, `reduction`, `map`, `nowait`, `depend`, `defaultmap`, `safelen`, `simdlen`, `aligned`, `nontemporal`, `uses_allocators`, and version-specific `order(...)`/`linear(... step(...))` spellings. `CHECK`/`OMP45`/`OMP50`/`OMP51`/`OMP52` lines define the canonical printed forms.

Dependencies/integration role: this is not a semantic-negative test; it validates pretty-printing and clause canonicalization from the parsed AST, including behavior after PCH serialization/deserialization. `-Wno-openmp-mapping` suppresses noise so printing checks stay focused.

Risks/study notes: highly sensitive to AST printer formatting decisions, whitespace normalization, and version-aware canonical spellings. It is the best file here for learning how Clang rewrites equivalent user syntax into normalized OpenMP pragma text.
