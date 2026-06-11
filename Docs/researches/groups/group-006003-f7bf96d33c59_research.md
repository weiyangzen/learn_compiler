## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_lastprivate_messages.cpp`
Purpose: negative/positive Clang `-verify` test for `#pragma omp target` + `teams distribute parallel for simd` with `lastprivate`, covering parser errors, semantic restrictions, and OpenMP 4.5 vs 5.1 behavior.

Important symbols/configuration:
- `RUN:` lines exercise both `-fopenmp` and `-fopenmp-simd`, with version splits `omp45` and `omp51`.
- Helper types encode specific semantic failures: incomplete `S1`, mutable-vs-const `S2`, private assignment in `S3`, private constructors in `S4`/`S5`/`S6`.
- `h` and `A::x` are `threadprivate`, used to verify rejection in `lastprivate`.
- `foomain<I, C>` forces template-instantiation diagnostics; `main` covers non-template cases.
- Clause combinations test conflicts with `private`, `firstprivate`, `allocate`, `conditional:` modifier parsing, and references like `int &j = i`.

Dependencies:
- Relies on Clang’s OpenMP parser/sema, `-verify` expected diagnostics, and target-region lowering rules for data-sharing semantics.
- Uses `omp_default_mem_alloc` only as a parsed identifier in malformed `allocate` clauses.

Integration role:
- Regression coverage for `lastprivate` handling on the composite OpenMP directive, especially data-sharing classification and object-type legality.

Risks:
- Highly coupled to exact diagnostic wording and note placement.
- Template and version-tagged expectations can drift if OpenMP semantic rules or wording change.

Study notes:
- Good map of what Clang considers non-lastprivate-eligible: incomplete types, threadprivate vars, shared statics, const objects without writable state, and types lacking accessible copy/assignment paths.
- Also documents that loop vars are already predetermined in some contexts, so combining clauses can trigger conflict diagnostics.

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_linear_messages.cpp`
Purpose: diagnostic test for `linear` on `teams distribute parallel for simd`, focusing on clause syntax, distribute-specific restrictions, type requirements, and OpenMP 5.2 diagnostics.

Important symbols/configuration:
- `RUN:` lines cover `-fopenmp` and `-fopenmp-simd`, with extra `omp52` expectations under `-fopenmp-version=52 -DOMP52`.
- `xxx` checks regular frontend warnings still surface inside OpenMP clauses (`step_sz` uninitialized).
- `test_linear_colons()` stresses colon parsing and namespace/static-member forms like `B::ib`, `B::bfoo()`, `::z`, `X::x`.
- `test_template` and `test_warn<LEN>` verify type/step diagnostics under instantiation, including zero-step warning.
- Shared helper types mirror invalid operands: incomplete `S1`, non-integral class objects, `threadprivate` `h`, and alias `C::x`.

Dependencies:
- Clang OpenMP parser/sema for `linear`, plus generic C++ name lookup and overload resolution diagnostics.
- Uses `omp_default_mem_alloc` in malformed `allocate` syntax coverage.

Integration role:
- Locks down a key rule visible in this file: on `distribute` directives, only loop iteration variables are allowed in `linear`.
- Also ensures clause parser robustness around nested-name-specifier colons and malformed expressions.

Risks:
- Some failures depend on multiple overlapping diagnostics from C++ parsing and OpenMP sema, which can be fragile.
- Version-specific expectations (`omp52`) can need churn if spec interpretation changes.

Study notes:
- This file is useful for separating two validation layers: first “is this a variable/loop-var?” then “is its type integral or pointer?”.
- The repeated template/non-template duplication suggests coverage for both immediate and instantiated diagnostics is intentional.

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_loop_messages.cpp`
Purpose: broad canonical-loop-form and control-flow diagnostic suite for `teams distribute parallel for simd`, including iterator-based loops, step-direction checks, clause conflicts on loop vars, and forbidden control flow in SIMD regions.

Important symbols/configuration:
- `RUN:` lines split OpenMP 4.5 (`omp4`) vs newer (`omp5`) because accepted loop conditions differ, notably `!=`.
- `test_iteration_spaces()` covers canonical induction-variable rules for integers, chars, pointers, references, invalid floating induction vars, malformed init/cond/inc clauses, signedness/step-direction mismatches, and `collapse(2)`.
- `sii` is `threadprivate`; use in loop control verifies predetermined-linear restrictions.
- Custom iterator types `Iter0`, `Iter1`, `GoodIter` plus minimal `std::iterator_traits` model Clang’s random-access-iterator acceptance path and failure modes when iteration count cannot be computed.
- Template cases `TC<IT, ST>` and `dotest_gt` force compile-time step-direction reasoning under instantiation.
- `test_loop_break`, `test_loop_eh`, `test_loop_firstprivate_lastprivate`, `test_ordered`, `test_nowait` cover forbidden `break`, `try`/`throw`/`return`, conflicting data-sharing clauses, and unsupported clauses.

Dependencies:
- Clang OpenMP canonical-loop analysis, iterator arithmetic/type checking, exception/control-flow restrictions for SIMD, and `-verify` tagged diagnostics.

Integration role:
- This is the most comprehensive loop-shape regression file in the subset, validating the front end’s normalization rules before codegen.
- It also checks interaction between general C++ constructs and OpenMP-specific structural constraints.

Risks:
- Dense multi-diagnostic expectations make the file sensitive to small changes in canonical-loop analysis order.
- Iterator warnings about non-trivially-copyable mapping depend on target/OpenMP mapping policy and wording.

Study notes:
- The file shows Clang distinguishes “syntactically canonical” from “provably monotonic in the required direction”.
- The iterator section is especially valuable for understanding how OpenMP loop analysis reuses C++ operator lookup to derive iteration space.

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_messages.cpp`
Purpose: general parser/sema regression test for the bare `teams distribute parallel for simd` directive, including placement, extra tokens, region control-flow restrictions, default data-sharing, clause validity, and version-gated clause support.

Important symbols/configuration:
- `RUN:` lines cover OpenMP 4.5, 5.0, and 5.1 for both `-fopenmp` and `-fopenmp-simd`, with tags `omp45`, `omp50`, `omp51`, `omp5`.
- `xxx` ensures ordinary uninitialized-variable warnings still appear inside the directive.
- File-scope standalone `#pragma omp teams distribute parallel for simd` intentionally tests “unexpected directive” outside a valid enclosing context.
- `main` exercises bad statements after the pragma, extra trailing tokens, label/goto interactions, `break` and `return` bans, `default(none)`, misplaced attribute syntax, and invalid `copyin`.
- `test_nontemporal()` and trailing `order(...)` cases capture version-dependent clause parsing and duplication rules.

Dependencies:
- Clang pragma parser, OpenMP semantic checks, and standard `-verify` line-tagging for version-specific expectations.

Integration role:
- Acts as a catch-all diagnostic harness for directive-level behavior not isolated to one clause family.
- Particularly useful for validating differences between pre-5.0 and 5.x support for `nontemporal` and `order`.

Risks:
- Very wording-sensitive because many cases depend on parser recovery diagnostics like “extra tokens” or “expected ')'”.
- The `default(none)` expected-error text appears truncated/typoed in the source (`ariable`), so updates must preserve exact emitted text or the test fails.

Study notes:
- This file is a compact reference for what is illegal structurally in an OpenMP combined loop region: illegal jumps, returns, unsupported clauses, and version-gated clause syntax.
- The version tags make it easy to see feature rollout across OpenMP revisions.

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_num_teams_messages.cpp`
Purpose: focused diagnostic test for the `num_teams` clause on `teams distribute parallel for simd`, covering syntax, type checking, positivity constraints, duplicates, and template instantiation.

Important symbols/configuration:
- `RUN:` lines use `-verify` under both `-fopenmp` and `-fopenmp-simd`.
- Template `tmain<T, int C>` checks both value-dependent legal use (`num_teams(C)`) and invalid type-name use (`num_teams(T)`).
- Tests malformed clause forms: missing parens, empty parens, unmatched parens, and extra trailing `)`.
- Semantic cases include non-integral ternary of `char *`, duplicate `num_teams`, incomplete `S1`, negative constants, unsigned negative literal spelling, and floating-point literal rejection.
- `main` duplicates coverage in non-template context and anchors instantiation with `tmain<int, 10>(argc)`.

Dependencies:
- Clang OpenMP clause parser/sema and template instantiation diagnostics.

Integration role:
- Narrow regression suite for one clause, likely ensuring consistent behavior across pragma parsing and value checking in both dependent and non-dependent contexts.

Risks:
- Because `-10u` is accepted here, anyone reading casually might misread the intended rule; the test reflects constant-expression typing behavior rather than a simple textual negativity rule.
- Duplicate template/non-template coverage increases maintenance but guards both diagnostic paths.

Study notes:
- This file is useful for understanding the exact semantic contract: `num_teams` expects an integral expression and rejects compile-time strictly negative signed constants.
- The split between `C` and `T` demonstrates the difference between a non-type template parameter and a type parameter in clause parsing.

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_num_teams_messages_attr.cpp`
Purpose: attribute-syntax counterpart to the previous `num_teams` pragma test, verifying that `[[omp::sequence(...)]]` produces equivalent diagnostics for the same clause forms.

Important symbols/configuration:
- `RUN:` lines use `-fsyntax-only` with both `-fopenmp` and `-fopenmp-simd`.
- OpenMP directives are expressed as attributes: `[[omp::sequence(directive(target), directive(teams distribute parallel for simd ...))]]`.
- Coverage mirrors the pragma file: valid `num_teams(C)`, invalid `num_teams(T)`, missing/empty args, non-integral pointer ternary, duplicate clauses, incomplete `S1`, negative constant, accepted `-10u`, and floating literal rejection.
- `tmain<int, 10>(argc)` again triggers dependent-context checking.

Dependencies:
- Clang’s C++11 attribute parsing for OpenMP directive attributes plus the same OpenMP sema used by pragma syntax.

Integration role:
- Ensures feature parity between pragma-based and attribute-based OpenMP front-end paths for this clause family.

Risks:
- Since this intentionally mirrors the pragma test, divergence between files can hide missing coverage or create inconsistent expectations.
- Attribute parser recovery can differ subtly from pragma recovery; this file exists to catch exactly that.

Study notes:
- Best read side-by-side with the pragma variant: identical semantics, different frontend entry point.
- Confirms LLVM’s test strategy of duplicating clause diagnostics across both OpenMP syntaxes rather than assuming shared parser behavior is enough.
