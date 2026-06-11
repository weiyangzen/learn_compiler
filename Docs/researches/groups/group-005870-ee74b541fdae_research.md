## `sources/llvm-project/clang/test/OpenMP/for_lastprivate_messages.cpp`
- Purpose: negative semantic test for `#pragma omp for lastprivate` parsing and diagnostics across OpenMP 4.5 and 5.0, under both full OpenMP and `-fopenmp-simd`.
- Important symbols/configuration: `S1`..`S6`, `h`/`B::x` as `threadprivate`, `S2::S2s`/`S2::S2sc` static members, templated `foomain`, and dual verifier prefixes `omp45`/`omp50` to capture version-specific wording and `conditional:` modifier handling.
- Dependencies: Clang cc1 verifier comments (`expected-error`, `expected-note`, `omp45-error`, `omp50-error`), OpenMP clause parsing, C++ access control/copy semantics, and uninitialized-variable warnings.
- Integration role: exercises Sema rules for which entities may be `lastprivate`, including incomplete types, const objects, arrays, references, private/reduction/threadprivate variables, static data members, and OpenMP 5.0 `lastprivate(conditional: ...)`.
- Risks: highly brittle to diagnostic wording, access-control implementation, and OpenMP-version gating; the file deliberately mixes parser failures with semantic failures, so small Sema changes can cascade through many expected lines.
- Study notes: useful as a catalog of `lastprivate` eligibility rules; pay attention to how class copy/assignment availability and data-sharing attributes interact, and to the 4.5 vs 5.0 split around `conditional:`.

## `sources/llvm-project/clang/test/OpenMP/for_linear_codegen.cpp`
- Purpose: IR/codegen regression test for `omp for linear(...)` lowering in C++, including plain OpenMP, `-fopenmp-simd`, lambdas, and Clang blocks.
- Important symbols/configuration: allocator enum with `omp_low_lat_mem_alloc`, template `S<T>`, `SS` with scalar, bit-field, and reference members, `SST<T>`, globals `g`/`g1`, `LAMBDA` and `BLOCKS` feature branches, and extensive `CHECK1`/`CHECK3`/`CHECK4` FileCheck expectations.
- Dependencies: OpenMP runtime entrypoints like `__kmpc_fork_call`, `__kmpc_for_static_init_*`, `__kmpc_alloc/free`, Clang lambda/block lowering, and generated LLVM IR symbol shapes.
- Integration role: validates that Clang captures linear start values, computes per-iteration increments, performs last-iteration writeback for linear variables, handles pointer/reference/bit-field cases, and suppresses runtime calls in `-fopenmp-simd` mode.
- Risks: very sensitive to IR shape, temporary allocation strategy, naming, and runtime ABI details; even harmless codegen refactors can invalidate many checks.
- Study notes: the most instructive parts are the `.omp_outlined` functions and `.omp.linear.pu` blocks, which show how linear privatization and final propagation are implemented for scalars, pointers, references, and captured lambda/block state.

## `sources/llvm-project/clang/test/OpenMP/for_linear_messages.cpp`
- Purpose: diagnostic coverage for `linear` clause parsing and semantic checks, including OpenMP 5.2 syntax updates and deprecations.
- Important symbols/configuration: `xxx` for uninitialized-step warnings, `test_linear_colons()` for `:` vs `::` parsing edge cases, templates `test_template`/`test_warn`, `S1`..`S5`, threadprivate `h` and `C::x`, and `OMP52` branches testing `step(...)`, `val`, duplicate modifiers, and deprecated old syntax.
- Dependencies: Clang parser/Sema for OpenMP clauses, C++ name lookup, template instantiation notes, and verifier prefixes `expected`/`omp52`.
- Integration role: checks admissible linear variables and step expressions, version-gated syntax evolution, interaction with `ordered(1)`, and diagnostics for non-integral/non-pointer types, threadprivate state, incomplete types, and malformed clauses.
- Risks: parser tests around `:` tokenization and OpenMP 5.2 grammar are easy to break during syntax refactors; template-instantiation note locations also make this file fragile.
- Study notes: this file is the semantic counterpart to the codegen test; it is especially useful for understanding how OpenMP 5.2 reshaped `linear` syntax from `linear(modifier(var))` toward `linear(var : modifier, step(...))`.

## `sources/llvm-project/clang/test/OpenMP/for_loop_auto.cpp`
- Purpose: AST-print regression test proving that C++20 abbreviated function templates and range-for syntax survive `#pragma omp parallel for`.
- Important symbols/configuration: single function `do_loop(const auto &v)` and FileCheck assertions on pretty-printed output; run lines cover both fresh parse and PCH replay for OpenMP and `-fopenmp-simd`.
- Dependencies: Clang AST printer, C++20 `auto` parameters, range-based `for`, and OpenMP directive attachment.
- Integration role: ensures OpenMP does not disrupt the AST/printing pipeline for range-for loops with deduced parameter types.
- Risks: narrow scope means any AST-print formatting change can fail the test even if semantics are unchanged.
- Study notes: minimal but useful as a “printer smoke test”; unlike most files here, it is about representation fidelity rather than diagnostics or IR lowering.

## `sources/llvm-project/clang/test/OpenMP/for_loop_messages.cpp`
- Purpose: large negative test suite for canonical OpenMP `for` loop form, iterator support, control-flow restrictions, nesting rules, and version differences between OpenMP 4.x and 5.x.
- Important symbols/configuration: scalar loop examples in `test_iteration_spaces`, iterator model types `Iter0`/`Iter1`/`GoodIter`/`GoodIter1`, templated `TC`/`dotest_gt`, threadprivate `sii`, named-loop tests via `-fnamed-loops`, and many `omp4`/`omp5` verifier splits.
- Dependencies: Clang OpenMP canonical-loop analysis, C++ overload resolution for iterators, exception/control-flow diagnostics, and parser support for range-for rejection in OpenMP 4.5.
- Integration role: central Sema coverage for accepted loop variables, canonical init/cond/inc forms, sign-consistent step direction, collapse/non-rectangular nest analysis, iterator arithmetic requirements, forbidden `break`/`return`, and data-sharing conflicts on the loop variable.
- Risks: extremely broad and therefore sensitive to diagnostic rewording, iterator semantic changes, and OpenMP canonical-loop rule updates; failures can be hard to localize because many concepts are mixed together.
- Study notes: treat this as the reference map for canonical-loop rules. The iterator half is especially valuable because it shows the exact minimal operator set Clang expects for random-access iterator loops.

## `sources/llvm-project/clang/test/OpenMP/for_lst_private_codegen_c.c`
- Purpose: C codegen test for OpenMP 5.2 `lastprivate(conditional: ...)` lowering on `omp parallel for`.
- Important symbols/configuration: global array `A`, `condlastprivate()`, variables `x/y/z/k`, and FileCheck patterns asserting synthesized globals like `pl_cond.x_*` and critical sections `@.gomp_critical_user_pl_cond.*`.
- Dependencies: OpenMP 5.2 parser/Sema, LLVM IR generation, and OpenMP runtime critical-section ABI via `__kmpc_critical`/`__kmpc_end_critical`.
- Integration role: verifies that conditional lastprivate state is tracked per variable with dedicated storage and serialized updates when candidate “last” assignments occur conditionally inside the loop body.
- Risks: ABI-facing symbol naming and critical-section lowering details are brittle; this test will move if Clang changes the strategy for conditional lastprivate bookkeeping.
- Study notes: the key observation is that conditional lastprivate is not a simple end-of-loop copyback; codegen materializes extra globals and guarded runtime synchronization per tracked variable.

## `sources/llvm-project/clang/test/OpenMP/for_misc_messages.c`
- Purpose: C-focused parser and Sema diagnostics for miscellaneous `omp for` errors: placement, invalid clauses, token junk, `collapse`, `private`/`lastprivate`/`firstprivate`, and newer `order` clause syntax.
- Important symbols/configuration: top-level invalid directives, `test_branch_protected_scope`, clause-specific helpers like `test_collapse()` and `test_loop_messages()`, and versioned verifier prefixes `omp45`/`omp50`/`omp51`.
- Dependencies: C-mode OpenMP parsing, label/branch scope analysis, clause grammar validation, and data-sharing diagnostics.
- Integration role: fills gaps not covered by the bigger C++ loop files, especially C parser behavior, extra-token recovery, illegal branching into/out of OpenMP regions, and `order(concurrent)` diagnostics as the feature appears in newer versions.
- Risks: mixed parser-recovery and semantic checks are sensitive to token-consumption behavior; one grammar change can alter many subsequent expected diagnostics.
- Study notes: this is a good file to study parser recovery strategy because it intentionally feeds malformed clauses and punctuation variants to confirm the exact error path.

## `sources/llvm-project/clang/test/OpenMP/for_non_rectangular_codegen.c`
- Purpose: codegen test for collapsed non-rectangular loop nests in C, plus a `-fopenmp-simd` comparison path.
- Important symbols/configuration: `collapsed(int mp)` with `collapse(3)` over loops where the inner bound depends on outer `j`; FileCheck asserts detailed index linearization/de-linearization math in the full OpenMP case and plain nested loops in the SIMD-only case.
- Dependencies: OpenMP runtime scheduling (`__kmpc_for_static_init_8`, barriers), Clang collapsed-loop canonicalization, and LLVM IR math for mapping a non-rectangular nest onto a single iteration space.
- Integration role: verifies that full OpenMP lowering computes a flattened iteration count and reconstructs `j/i/i0` from the linear IV, while `-fopenmp-simd` preserves normal nested control flow without runtime worksharing calls.
- Risks: extremely sensitive to arithmetic formulation, signedness, IV width, and scheduling-lowering details; non-rectangular-collapse logic is subtle and easy to regress.
- Study notes: this file is useful for understanding Clang’s flattening algorithm. The IR shows explicit lower/upper bound normalization, total-trip-count construction, and reverse mapping from the flat IV back to original loop indices.

## `sources/llvm-project/clang/test/OpenMP/for_order_messages.cpp`
- Purpose: semantic test for restrictions inside `order(concurrent)` regions across OpenMP 5.0, 5.1/5.2, and 6.0.
- Important symbols/configuration: `omp_get_num_threads()` as the banned runtime call, nested `atomic`, `unroll`, `target`, and several combined constructs under `order(concurrent)` or `order(reproducible|unconstrained: concurrent)`.
- Dependencies: OpenMP version gating, construct-nesting checks, and runtime-API call detection within concurrent-order regions.
- Integration role: encodes the rule evolution stated in the header comment: OMP 5.x allows only a restricted set of strictly nestable constructs, while OMP 6.0 additionally permits `atomic` and loop-transformation constructs.
- Risks: easy to destabilize when the frontend’s allowed-construct tables or diagnostic wording change; version splits must stay aligned with spec interpretation.
- Study notes: concise but high-value for spec evolution. The file is mostly about region legality rather than loop form, so it complements `for_loop_messages.cpp`.

## `sources/llvm-project/clang/test/OpenMP/for_ordered_clause.cpp`
- Purpose: diagnostic test for the `ordered` clause on `omp for`, especially the parameterized form and its interaction with `collapse`.
- Important symbols/configuration: template `tmain<T,S,N,ST>`, helper `foobool`, numerous malformed `ordered(...)` spellings, large constants, non-ICE expressions, and checks that `ordered(n)` requires enough nested loops and must be compatible with `collapse`.
- Dependencies: Clang constant-expression evaluation, OpenMP clause parsing, template-instantiation diagnostics, and multi-loop counting for ordered regions.
- Integration role: validates parser recovery, positivity/range requirements for the ordered parameter, duplicate-clause rejection, “value does not refer to a value” cases, and the rule that `ordered` parameter must be at least the `collapse` parameter.
- Risks: a classic brittle parser/Sema test because it mixes syntax errors, ICE rules, and loop-counting notes; template note line numbers can shift easily.
- Study notes: good reference for the old `ordered`-clause model on `omp for`. The repeated “expected N for loops” diagnostics are the key behavioral checks.

## `sources/llvm-project/clang/test/OpenMP/for_private_codegen.cpp`
- Purpose: IR/codegen regression test for `private(...)` lowering on `omp for` in C++, including arrays, class objects, references, globals/statics, lambdas, and blocks.
- Important symbols/configuration: template `S<T>`, globals `g`/`g1`, templated `tmain<T>()`, duplicate private entries in pragmas, `svar`/`sfvar`, and `CHECK1`/`CHECK3`/`CHECK4` FileCheck blocks for plain, lambda, and block-based lowering.
- Dependencies: OpenMP runtime worksharing calls, C++ ctor/dtor emission for privatized class/array state, lambda/block capture lowering, and `-fopenmp-simd` checks ensuring no runtime calls there.
- Integration role: confirms that private variables get thread-local storage, arrays/classes are default-constructed and destroyed in the outlined function, references are reified into privatized objects/pointers, and globals/statics captured through lambdas/blocks behave consistently.
- Risks: very sensitive to constructor/destructor emission strategy, temporary layout, block ABI, and IR naming; duplicate-variable entries in `private(...)` also make it a corner-case-heavy test.
- Study notes: inspect the outlined functions for lifetime behavior. Compared with the `linear` codegen file, this one focuses on privatization storage and object lifetime rather than per-iteration arithmetic or final writeback.
