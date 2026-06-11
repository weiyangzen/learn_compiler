## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_lastprivate_codegen.cpp`

- Purpose: codegen regression test for `#pragma omp target teams distribute simd lastprivate(...)`, checking both host fallback and target-offload lowering rather than semantics diagnostics (`expected-no-diagnostics`).
- Configuration matrix: exercises `-fopenmp` and `-fopenmp-simd`, two target triples (`powerpc64le-*`, `i386-*`), and PCH reuse. `CHECK1/3/5/7/9/11/13/15` split expectations by target width, offload mode, and `LAMBDA` vs non-`LAMBDA` source path.
- Important source symbols:
  - `template <class T> struct S` with ctor/dtor/conversion operator gives a non-trivial type for copy/construct/destroy checks.
  - `template <typename T> T tmain()` tests templated lowering of `lastprivate` on scalar, array, object array, and reference entries.
  - `main()` has two variants: `LAMBDA` path stresses captured globals/refs/volatile access; non-`LAMBDA` path stresses explicit mapping/offload runtime setup.
- Important codegen expectations:
  - Offload entry functions `__omp_offloading_*` and outlined team functions are emitted and invoked via `__tgt_target_kernel` or host fallback calls.
  - Team-distribute scheduling uses `__kmpc_fork_teams`, `__kmpc_for_static_init_4`, and `__kmpc_for_static_fini`.
  - `lastprivate` copies back the final iteration state for scalars, arrays, object arrays, and references; non-trivial objects use ctor/dtor plus `llvm.memcpy`-based element copy loops.
  - Pointer-size/ABI differences are explicit: ppc64le checks use 64-bit pointer-cast paths and align 8; i386 checks use 32-bit pointer/value passing and different `memcpy` intrinsics.
- Dependencies/integration role: tied to Clang OpenMP lowering, LLVM IR shape, libomp/libomptarget runtime entrypoints, and ABI-sensitive argument packing in `__tgt_kernel_arguments`.
- Risks:
  - Highly brittle against benign IR changes because checks pin allocas, alignment, outlined function signatures, and copy-loop structure.
  - Duplicated clause entries (`s_arr, s_arr`, `var, var`) make this a useful corner-case test, but also increase maintenance noise.
  - Auto-generated assertions reduce manual drift but still require regeneration when lowering changes intentionally.
- Study notes: compare `CHECK9/11` against `CHECK13/15` to separate full target-offload lowering from `-fopenmp-simd` local lowering; compare `CHECK1/3` against `CHECK9/11` to isolate lambda-capture handling versus explicit map/offload setup.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_lastprivate_messages.cpp`

- Purpose: negative/diagnostic test for `lastprivate` clause parsing and semantic restrictions on `target teams distribute simd`.
- Configuration: `-verify` runs under default OpenMP, OpenMP 4.0/4.5 (`le45`/`le50` prefixes), and `-fopenmp-simd`. Version gating is used for allocator and `map`-interaction diagnostics.
- Important symbols:
  - `S1` incomplete type; `S2`/`S3`/`S4`/`S5`/`S6` encode constness, mutable fields, private assignment, private/default constructors, and copy-construction edge cases.
  - `h` and `A::x` are `threadprivate`; `B::x` imports the latter through a namespace alias.
  - `foomain<I,C>` replays the same restrictions in template instantiation context.
- Coverage highlights:
  - Parser errors: missing parentheses, empty clauses, malformed comma lists, bogus `allocate(...)` syntax, and bad `conditional:` modifier parsing.
  - Semantic errors: non-variable expressions, incomplete types, const-qualified variables/arrays, static shared members, threadprivate variables, private/firstprivate conflicts, and objects requiring inaccessible constructors or assignment operators.
  - Positive/near-positive cases: plain scalars, references, static locals, and some arrays are accepted where permitted.
  - Version-specific behavior: `lastprivate(k) map(k)` is rejected only for older OpenMP modes (`le45`).
- Dependencies/integration role: drives Clang OpenMP Sema for clause parsing, data-sharing classification, copyability checks, allocator clause validation, and version-conditioned diagnostics.
- Risks:
  - Very dependent on exact wording and note placement of diagnostics.
  - Template instantiation notes are part of the contract, so unrelated Sema note-routing changes can break it.
  - Several tests deliberately layer multiple failures on one pragma, which is useful for coverage but harder to localize when behavior shifts.
- Study notes: `main()` is the primary matrix for user-facing diagnostics; `foomain<S4,S5>` confirms the same checks survive template substitution and delayed instantiation.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_linear_messages.cpp`

- Purpose: diagnostic coverage for `linear(...)` on `target teams distribute simd`, especially the distribute-specific rule that only loop iteration variables may appear.
- Configuration: runs under `-fopenmp` and `-fopenmp-simd`; extra `omp52` verify prefix enables OpenMP 5.2-specific diagnostics.
- Important symbols:
  - Allocator handle declarations support malformed `allocate(...)` syntax tests adjacent to `linear(...)`.
  - `B`, `X::x`, `z`, `C1`, `C2` stress parsing of scope resolution, nested-name specifiers, and colon ambiguity.
  - `test_template` and `test_warn` cover type constraints and zero-step warnings in templates.
  - `S1`..`S5`, plus threadprivate `h` and namespace-imported `C::x`, mirror object/thread-local restrictions.
- Coverage highlights:
  - Parser errors for missing clause parentheses and malformed lists.
  - Semantic rejection of non-loop variables, non-variable expressions, incomplete types, non-integral/non-pointer linear items, and threadprivate variables.
  - Warning path for uninitialized linear step (`step_sz`) and zero linear step (`LEN == 0`).
  - Template-instantiation notes ensure these diagnostics survive substitution.
- Dependencies/integration role: exercises OpenMP clause parsing plus Sema’s distribute-loop rule enforcement, type checking for linear steps/items, and general C++ name lookup in pragma contexts.
- Risks:
  - Colon-heavy cases intentionally mix OpenMP syntax with C++ scope resolution; parser changes can shift which diagnostic fires first.
  - Some tests expect multiple simultaneous errors on one clause, so ordering instability can matter.
  - The warning on zero step is policy-sensitive and could change with future wording.
- Study notes: `test_linear_colons()` is the best compact summary of parser ambiguity handling; `foomain` vs `main` shows the same rules in templated and non-templated contexts.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_loop_messages.cpp`

- Purpose: broad syntax/Sema test for the loop form attached to `target teams distribute simd`, including canonical loop analysis, iterator support, control-flow restrictions, and clause conflicts.
- Configuration: dual-mode verification for OpenMP 4.5 vs newer OpenMP (`omp4`/`omp5`) and for `-fopenmp` vs `-fopenmp-simd`; C++11 exceptions are enabled because the file tests `try`/`throw` bans inside SIMD regions.
- Important symbols:
  - `S` provides a type with inaccessible default ctor for `firstprivate/lastprivate` interaction tests.
  - `sii`/`globalii` are threadprivate/thread-local loop-variable edge cases.
  - `GoodIter`, `Iter0`, `Iter1`, plus overloaded `operator+/-`, model valid and invalid random-access iterators.
  - Templates `TC` and `dotest_gt` drive direction/step validation through compile-time constants.
- Coverage highlights:
  - Canonical loop requirements: valid init/condition/increment forms, integer vs floating induction vars, step sign consistency, range-for rejection, and `!=` acceptance only in newer OpenMP.
  - Predetermined data-sharing rules for loop vars: conflicts with `firstprivate`, `private`, `lastprivate`, and threadprivate status.
  - Iterator lowering rules: requires random-access semantics and computable trip counts via `operator-`.
  - Control-flow/region restrictions: `break` out of the OpenMP loop is rejected, `try`/`throw`/`return` are banned in the SIMD region, `ordered` is invalid here, duplicate `nowait` is rejected.
- Dependencies/integration role: central Sema regression suite for OpenMP canonical-loop recognition, iteration-space calculation, OpenMP-version-specific condition rules, and restricted-statement checking in combined target/teams/distribute/simd regions.
- Risks:
  - Extremely sensitive to diagnostic wording and operator-overload resolution details.
  - Template-instantiated step-direction notes are easy to perturb if constant-evaluation or canonicalization changes.
  - Mixed OpenMP-version expectations mean spec updates can require widespread note/error rebasing.
- Study notes: `test_iteration_spaces()` covers the canonical scalar loop rules; `test_with_random_access_iterator()` covers iterator-specific reasoning; `test_loop_eh()` and `test_loop_break()` cover region-body legality rather than loop-shape analysis.
