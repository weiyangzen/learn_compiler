## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_collapse_messages.cpp`
Purpose: negative parser/semantic test for the OpenMP `collapse` clause on `#pragma omp distribute parallel for simd`, exercised under both `-fopenmp` and `-fopenmp-simd`, and across pre-C++11/C++11 modes. It verifies exact diagnostics for malformed syntax, non-constant expressions, non-positive values, duplicate clauses, wrong symbol kinds, and mismatched loop depth.

Important symbols/configuration: `foo()` and `foobool(int)` are minimal helpers to trigger statement-vs-loop and non-ICE cases. `tmain<T,S,N,ST>` is the main template driver; template parameters let the test instantiate positive and negative constant-expression scenarios such as `collapse(N)` with `N=-1` and `collapse(ST)` with `ST=-2`. `S1` and template parameter `S` are used to confirm type names are rejected as values. `#if __cplusplus <= 199711L` splits expected diagnostics where `argv[1]=2` is not an acceptable integral constant expression and wording differs by language mode.

Dependencies: depends on Clang’s `-verify` harness and OpenMP front-end semantics for combined `target` + `teams` + `distribute parallel for simd`. The file also depends on template instantiation notes being emitted for delayed diagnostics.

Integration role: this is a front-end regression test for clause parsing and semantic validation, not runtime behavior. It protects diagnostic stability for `collapse` handling in a combined directive where loop-count requirements are enforced after clause evaluation.

Risks: diagnostic wording is intentionally brittle; parser wording changes, note-count changes, or altered constant-expression rules can break the test. The file also mixes parse errors with semantic errors in one sequence, so small recovery changes may shift later expected diagnostics.

Study notes: pay attention to the distinction between clause argument validation and subsequent loop-nest validation. Several cases intentionally produce both a clause diagnostic and an “expected N for loops” note/error, showing that Clang carries the `collapse` value forward even after partial recovery.

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_copyin_messages.cpp`
Purpose: negative test coverage for the `copyin` clause on `#pragma omp distribute parallel for simd`. It checks syntax recovery and semantic restrictions, especially that `copyin` accepts only threadprivate variables with accessible copy-assignment.

Important symbols/configuration: `S2`/`S3` provide assignable classes, while `S4` and `S5` deliberately hide `operator=` privately to force access-control diagnostics. Globals `k`, `h`, `l`, `m` are marked `#pragma omp threadprivate(...)`; namespace `A::x` is threadprivate, and namespace `B` re-exports it via `using A::x` to test name lookup. `ST<T>::s` is a static template member intentionally not marked threadprivate. `tmain<T,S,N>` repeats the same matrix of failures under template instantiation so the test also checks note emission from instantiated contexts.

Dependencies: relies on OpenMP threadprivate semantics in Clang Sema, normal C++ access control, namespace aliasing/using-declaration lookup, and the `-verify` test harness. It is compiled under both `-fopenmp` and `-fopenmp-simd`.

Integration role: guards semantic analysis for `copyin` on a combined worksharing/SIMD directive. It confirms that the front-end rejects expressions, non-threadprivate locals/statics, type names, and threadprivate variables whose copy assignment is inaccessible.

Risks: access-control diagnostic counts are version-sensitive because some cases expect two or three identical errors due to how the clause is checked internally. Any change in threadprivate handling for namespace aliases or static data members could also invalidate expectations.

Study notes: the meaningful distinction is not just “is this a variable,” but “is this exactly a threadprivate variable with usable assignment semantics.” `B::x` is especially useful for understanding whether threadprivate identity survives a `using` declaration.

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_default_messages.cpp`
Purpose: verifies parsing and semantics of the `default` clause on `#pragma omp distribute parallel for simd`, including OpenMP 5.0 vs 5.1 behavior. The file focuses on accepted keywords, duplicate clause rejection, and enforcement of explicit data-sharing attributes under `default(none)` and related enclosing contexts.

Important symbols/configuration: run lines explicitly vary `-fopenmp-version=50` and an `OMP51` macro path to cover newer `default(firstprivate)` and `default(private)` options. `x` and anonymous-namespace `y` are static globals used to show that OpenMP 5.1 defaults still require explicit sharing decisions in this directive context. `tmain<T,N>` and `main` both contain near-duplicate cases so the test covers template instantiation notes as well as ordinary function scope. The nested `#pragma omp parallel default(none)` around the target/teams/distribute directive checks interaction with an enclosing default-sharing region.

Dependencies: depends on version-gated OpenMP parsing in Clang, `-verify`, and data-sharing analysis across nested directives. `foo()` is only declared because runtime behavior is irrelevant.

Integration role: regression coverage for front-end enforcement of `default(...)` semantics on a combined directive, especially where OpenMP 5.1 extended accepted clause values but did not remove explicit-sharing requirements for referenced variables.

Risks: this file is sensitive to spec-interpretation changes in default data-sharing across combined/nested directives. Because it expects duplicate notes in template and non-template contexts, subtle changes in how Clang attributes a variable reference to an enclosing `default(none)` can break counts.

Study notes: the key behavior is that parsing acceptance and semantic usability are separate. For example, `default(shared)` may parse, but variables can still require explicit attributes because of an enclosing `parallel default(none)` or directive-specific rules.

## `sources/llvm-project/clang/test/OpenMP/distribute_parallel_for_simd_dist_schedule_messages.cpp`
Purpose: negative test for the `dist_schedule` clause on `#pragma omp distribute parallel for simd`. It validates syntax, required `static` kind selection, optional chunk expression typing, and duplicate-clause rejection.

Important symbols/configuration: run lines pin `-triple x86_64-apple-macos10.7.0`, likely to keep host configuration stable while still testing front-end diagnostics only. `tmain<T,N>` defines locals `b, c, d, e, f, g, k`, a `char **argv`, and static `a`, though only `argc`, `argv`, and `k` materially participate in clause tests. `S1` is a forward declaration used to confirm type names are rejected as values. Cases include malformed `dist_schedule`, empty clauses, missing `static`, extra tokens, non-integral chunk expressions from ternaries yielding `char *`, duplicate `dist_schedule`, and assignment expressions inside the chunk slot.

Dependencies: depends on OpenMP clause parsing/semantic analysis and Clang `-verify`. Template instantiation in the return statement ensures the same diagnostics are checked for both `int` and `char` substitutions.

Integration role: protects the front-end contract for `dist_schedule(static[, chunk])` on the combined distribute directive. Since this clause affects how teams receive loop chunks, the parser and semantic gatekeeping need to reject malformed or non-integral schedules early.

Risks: diagnostics around `argv[1]=2` and the ternary `argc > 0 ? argv[1] : argv[2]` rely on exact type deduction and parse recovery, so wording/order may shift if expression classification changes. The deliberate use of extra `)` also makes the test sensitive to token-recovery behavior.

Study notes: this file is mostly about clause-shape validation rather than scheduling semantics. The important invariant is that only `static` is accepted here, and any optional chunk expression must still satisfy ordinary integral-expression typing rules.
