## `sources/llvm-project/clang/test/OpenMP/target_simd_private_messages.cpp`
Purpose: negative semantic test for `#pragma omp target simd private(...)` parsing and diagnostics under both `-fopenmp` and `-fopenmp-simd`. It exercises malformed clause syntax, invalid list items, class/member access corner cases, template instantiation paths, and `allocate(...)` interaction.

Important symbols/configuration:
- `// RUN:` uses `-verify` and `-Wuninitialized` for diagnostic matching.
- Forward-declared `struct S1`, threadprivate globals `h` and `A::x`, and classes `S4`/`S5`/`S6`/`S7` create specific failure modes:
  - incomplete types in `private`
  - inaccessible default constructors for privatization
  - invalid member expressions like `private(s.a)`
  - allocator clause requiring `uses_allocators`
- Templates `foomain`, `S6<T>`, `S7<T>` ensure diagnostics survive instantiation.

Dependencies/integration role:
- Depends on Clang’s OpenMP parser/sema, especially target-simd privatization rules, C++ access control, and threadprivate checks.
- Serves as a regression net for diagnostic wording and note locations in templated and non-templated code.

Risks:
- Highly coupled to exact diagnostics and note phrasing; wording changes will break the test.
- Some coverage mixes parser and sema failures on single lines, which can make failures harder to localize.
- `-Wuninitialized` is enabled but only lightly used here; warning ordering could affect stability.

Study notes:
- Useful cases: references (`private(j)`), static locals (`private(m)` accepted), incomplete externs, class members via `this->a`, and invalid privatization of threadprivate objects.
- The allocator case documents that `omp_thread_mem_alloc` on `target simd` is warned as unspecified and rejected unless declared in `uses_allocators`.

## `sources/llvm-project/clang/test/OpenMP/target_simd_reduction_messages.cpp`
Purpose: exhaustive diagnostic test for `target simd reduction(...)` across OpenMP 4.5, 5.1, 5.2, and 6.0, with both full OpenMP and SIMD-only modes. It validates parsing, operator legality, type constraints, object-sharing rules, and version-specific behavior.

Important symbols/configuration:
- Dense `// RUN:` matrix varies `-fopenmp-version` and C++ language mode.
- `expected,omp45/omp51/omp52/omp60` tags encode version-dependent diagnostics:
  - `-` reduction deprecation in 5.2
  - changed accepted identifiers in 6.0
  - `uses_allocators` rejection on OpenMP 4.5
  - `task` modifier rejection on `target simd`
- Test fixtures:
  - `S2`, `S3`, `S4`, `S5`, `S6` cover overloaded operators, constness, inaccessible constructors, and assignment failures.
  - `h`, `k`, `A::x` cover threadprivate restrictions.
  - `tmain<T>` forces the same checks through templates and different arithmetic types.

Dependencies/integration role:
- Targets Clang OpenMP reduction sema, version gating, and C++ overload/access resolution.
- Also checks interaction with `allocate(...)` and `uses_allocators(...)` on the same directive.

Risks:
- Extremely sensitive to standard-version and OpenMP-version diagnostic text.
- Many multi-error lines intentionally stack parser/sema failures; a parser recovery change can shift later diagnostics.
- Template instantiation notes are part of the contract here.

Study notes:
- Good reference for what reduction list items may be: variables, array elements/sections only.
- Shows key failures: incomplete types, const-qualified objects, threadprivate vars, non-shared references, duplicate appearances, invalid operators for operand type, and inability to synthesize reduction temporaries/assignments.

## `sources/llvm-project/clang/test/OpenMP/target_simd_safelen_messages.cpp`
Purpose: parser/sema test for `target simd safelen(...)` clause diagnostics. It checks syntax recovery, constant-expression enforcement, positivity rules, duplicate clause rejection, and template instantiation behavior.

Important symbols/configuration:
- `// RUN:` covers OpenMP and OpenMP-SIMD across C++98/C++11.
- `// expected-note@* 0+{{declared here}}` supports flexible constant-expression note matching.
- Template `tmain<T,S,N,ST>` drives cases where `ST`/`N` are compile-time integers and `argc`/`argv` are not.
- Positive examples: `safelen((ST > 0) ? 1 + ST : 2)` and `safelen(4)`.
- Negative examples: missing parentheses, empty clause, non-ICE expressions, nonpositive values, duplicated `safelen`, type names (`S`/`S1`), and assignment expressions in the clause.

Dependencies/integration role:
- Exercises OpenMP clause parsing and constant-expression checking in Clang sema.
- The final malformed pragma followed by `foo();` also checks directive-to-statement validation (`must be a for loop`).

Risks:
- Constant-expression diagnostics differ between C++98 and later; the test already branches on that.
- Error recovery around malformed pragmas is brittle and can change multiple subsequent diagnostics.

Study notes:
- `safelen` must be a strictly positive integral constant expression.
- Template non-type parameters are used to distinguish “compile-time known but invalid” (`N`, `ST <= 0`) from “not an ICE” (`argc`, `foobool(argc)`).

## `sources/llvm-project/clang/test/OpenMP/target_simd_simdlen_messages.cpp`
Purpose: companion diagnostic test for `target simd simdlen(...)`, including the extra semantic relation between `simdlen` and `safelen`.

Important symbols/configuration:
- Same run matrix style as `safelen` test.
- Template `tmain<T,S,N,ST>` reuses the same dependence-pattern loop body.
- Positive checks:
  - `simdlen(4)`
  - `simdlen(2), safelen(4)`
  - `simdlen(4), safelen(4)`
- Distinct semantic check:
  - `simdlen(8), safelen(4)` must diagnose `simdlen <= safelen`.

Dependencies/integration role:
- Covers parser recovery, ICE validation, positivity checks, duplicate clause rejection, and cross-clause semantic validation in Clang’s OpenMP handling.
- Mirrors the `safelen` suite, making it useful for comparing the two clause implementations.

Risks:
- Same fragility around parser recovery and standard-specific constant-expression diagnostics.
- The explicit `simdlen`/`safelen` ordering rule means changes in clause validation order can affect expected output.

Study notes:
- `simdlen` has the same “strictly positive ICE” requirement as `safelen`.
- This file is the visible source proving Clang checks the pairwise constraint `simdlen <= safelen` for `target simd`.

## `sources/llvm-project/clang/test/OpenMP/target_simd_tl_codegen.cpp`
Purpose: IR codegen test for `thread_limit` on `#pragma omp target simd` in OpenMP 5.1. It verifies host task creation and that thread-limit setup happens in the task entry before invoking the offloading function.

Important symbols/configuration:
- `// RUN:` emits LLVM IR and compares with `FileCheck`; also validates PCH replay.
- `thread_limit_target_simd()` contains:
  - `#pragma omp target simd thread_limit(2)`
  - an empty counted loop, chosen to keep IR minimal.
- `OMP51` checks assert:
  - host-side task allocation via `__kmpc_omp_task_alloc`
  - task begin/complete calls
  - internal `.omp_task_entry.` function
  - `__kmpc_set_thread_limit(..., 2)` emitted before calling the generated offload function

Dependencies/integration role:
- Depends on OpenMP lowering in Clang CodeGen and the libomp runtime entrypoints.
- Ensures ABI-level lowering shape for combined `target simd` with `thread_limit`.

Risks:
- FileCheck patterns are tightly bound to IR structure and helper naming conventions.
- Generated metadata/noalias scopes are partially checked; backend/lowering refactors may require bulk updates.

Study notes:
- The important semantic contract here is not loop vectorization; it is host task setup ordering around offload entry.
- Good example of how OpenMP combined directives can still lower through a task-entry trampoline on the host side.

## `sources/llvm-project/clang/test/OpenMP/target_simd_uses_allocators_codegen.cpp`
Purpose: host-side codegen test for `uses_allocators(...)` on `target simd`, especially dynamic allocator initialization from traits and allocator destruction after the outlined region.

Important symbols/configuration:
- `// RUN:` targets PowerPC host/offload configuration and checks LLVM IR; PCH path included.
- Visible OpenMP allocator ABI scaffolding:
  - `omp_allocator_handle_t` enum values
  - `omp_alloctrait_key_t`, `omp_alloctrait_value_t`, `omp_alloctrait_t`
- In `foo()`:
  - local `traits[10]`
  - local `my_allocator`
  - pragma `uses_allocators(omp_null_allocator, omp_thread_mem_alloc, my_allocator(traits))`

Dependencies/integration role:
- Tests CodeGen’s lowering of `uses_allocators` and `target simd` mapping.
- FileCheck asserts:
  - traits are firstprivatized/mapped
  - `__kmpc_init_allocator` is called inside the target region
  - allocator handle is stored as integer
  - `__kmpc_destroy_allocator` runs on region exit

Risks:
- ABI-sensitive: relies on allocator handle representation and runtime entrypoint names.
- Mapping constants (`sizes`, `maptypes`) are exact and can change with runtime/offload ABI adjustments.

Study notes:
- This is a concrete example of `uses_allocators` creating a runtime allocator from user-provided traits, not just passing predefined handles through.
- The test intentionally validates cleanup, so it is useful when studying lifetime semantics of OpenMP allocators in outlined regions.

## `sources/llvm-project/clang/test/OpenMP/target_task_affinity_codegen.cpp`
Purpose: large host/device codegen test for `affinity(...)` on `omp task` nested inside `target` regions, with both `-fopenmp` and `-fopenmp-simd`, multiple host/device triples, and host-fallback/device-side lowering.

Important symbols/configuration:
- `main()` uses a three-level structure:
  - `target data map(tofrom: A[0:1024])`
  - `target data use_device_ptr(A)`
  - `target defaultmap(none) is_device_ptr(A) map(tofrom: B[0:1024])`
  - nested `#pragma omp task shared(B) affinity(A[0:1024])`
- Comments enumerate expected map entries for each region.
- Multiple `CHECK` prefixes cover:
  - 64-bit PowerPC host (`CHECK1`)
  - 32-bit i386 host (`CHECK3`)
  - SIMD-only host behavior without runtime/offload (`CHECK5`, `CHECK7`)
  - target-device IR using host BC input (`CHECK9`, `CHECK11`)

Dependencies/integration role:
- Exercises Clang OpenMP lowering for:
  - target data mapping
  - `use_device_ptr` / `is_device_ptr`
  - task allocation and firstprivate capture plumbing
  - affinity descriptor construction via `kmp_task_affinity_info_t`
  - runtime registration `__kmpc_omp_reg_task_with_affinity`
- Also checks that `-fopenmp-simd` strips OpenMP runtime/offload machinery and leaves a plain loop.

Risks:
- Very sensitive to target pointer size, struct layout, and exact mapping ABI.
- Large autogenerated IR checks are high-maintenance when CodeGen changes.
- Because the task is inside target offload, failures can come from mapping, capture layout, or task lowering, not just affinity itself.

Study notes:
- The test clearly shows affinity lowering as base address plus byte extent derived from `A[0:1024]`.
- The `.omp_task_privates_map.` helper is key: it maps task private storage back to firstprivate pointers for the task entry.
- SIMD-only modes are intentionally used as a control to prove no OpenMP runtime calls are emitted there.

## `sources/llvm-project/clang/test/OpenMP/target_team_variable_codegen.cpp`
Purpose: target-device codegen smoke test for `omp_pteam_mem_alloc` applied to a local array inside `target teams distribute parallel for`, across AMDGPU, NVPTX, and SPIR-V targets.

Important symbols/configuration:
- `REQUIRES: amdgpu-registered-target`
- Host BC is produced first, then reused for device compilation with `-fopenmp-is-target-device`.
- Defines allocator enum including `omp_pteam_mem_alloc`.
- `main()` allocates `a`, maps it with `target data`, then inside the teams loop declares `int local_a[10];` and annotates it:
  - `#pragma omp allocate(local_a) allocator(omp_pteam_mem_alloc)`

Dependencies/integration role:
- Intended to cover backend-facing lowering of team-memory allocation on device targets.
- Current `FileCheck` body is only wildcard checks, so the value is mostly “compiles without diagnostics” across device triples.

Risks:
- Weak verification: no specific IR/property is asserted beyond successful compilation.
- Because the test is device-only and backend-sensitive, subtle regressions in memory-space placement may slip through unless other tests catch them.

Study notes:
- This file is better treated as a compilation coverage test than a precise ABI contract.
- The interesting part is the combination of local array storage plus `omp_pteam_mem_alloc` inside a teams/parallel loop nest.

## `sources/llvm-project/clang/test/OpenMP/target_teams_ast_print.cpp`
Purpose: AST-print roundtrip test for `#pragma omp target teams` and related clauses, including template instantiations and `threadprivate` printing.

Important symbols/configuration:
- `// RUN:` uses `-ast-print` under both `-fopenmp` and `-fopenmp-simd`, with PCH replay.
- Template `S<T>` checks printed `threadprivate(S::TS)` in primary and specialized templates.
- Template function `tmain<T, C>` exercises printing of:
  - bare `target teams`
  - `default(none)`, `private`, `firstprivate`, `shared`
  - `reduction(+:...)`, `reduction(max:...)`
  - `num_teams(C)`, `thread_limit(d * C)`
  - `allocate(argv)`
  - `allocate(my_allocator: f)` with `uses_allocators(my_allocator(traits))`
  - vendor extension `ompx_bare` with 3-argument `num_teams` and `thread_limit`
- `CHECK` blocks confirm both generic template form and instantiated specializations.

Dependencies/integration role:
- Validates AST pretty-printing stability for OpenMP clauses, template substitution, and directive formatting.
- Important for tooling, reproducers, and roundtrip fidelity rather than runtime semantics.

Risks:
- Formatting-sensitive: spaces, commas, and specialization spelling are all asserted.
- Vendor-extension printing (`ompx_bare`) can be especially brittle if pretty-printer style changes.

Study notes:
- Useful reference for how Clang normalizes printed OpenMP syntax, e.g. spacing in `reduction(^: e,f)` vs `reduction(&&: g)`.
- The file demonstrates that AST printing substitutes non-type template arguments (`C`, `5`, `1`) directly into printed clauses.
