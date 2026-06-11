## `sources/llvm-project/clang/test/OpenMP/target_teams_codegen_registration.cpp`
- Purpose: regression test for Clang OpenMP `target teams` offload entry registration on both host and target-device compilations, including PCH, `-fopenmp-version=45`, plain `-fopenmp`, and `-fopenmp-simd` negative coverage.
- Important configuration: wide `RUN:` matrix over `powerpc64le` and `i386`; host/device split via `-fopenmp-is-target-device` plus `-fopenmp-host-ir-file-path`; `SIMD-ONLY*` checks assert that SIMD-only mode emits no `__kmpc` or `__tgt` runtime calls.
- Important symbols: structs `SA`..`SE` and template `ST<x>` place `#pragma omp target teams` in methods, constructors, and destructors; globals `a1`, `a2`, `b1`, `b2`, `c1`, `d1`, `e1`, `t1`, `t2` exercise init-priority grouping; `bar` adds an extra standalone target region.
- IR expectations: checks cover emitted types, offload entry type `[[ENTTY]]`, target region symbol names `__omp_offloading_*`, `llvm.global_ctors` priorities `500/501/65535`, presence/absence of weak entry constants, and `!omp_offload.info` metadata for 12 regions.
- Dependencies/integration: tightly coupled to Clang CodeGen’s offload registration pipeline, global ctor synthesis, target-region naming, and metadata emission; also validates that host-only builds without target flags suppress target registration.
- Risks: brittle by design against IR layout, mangling, ctor ordering, metadata shape, and runtime ABI changes; duplicated RUN matrices increase maintenance cost.
- Study notes: this is a dense “whole pipeline” test for registration semantics, not target execution correctness; the init-priority cases are useful for understanding how offloaded regions inside global object lifetimes are grouped into startup functions.

## `sources/llvm-project/clang/test/OpenMP/target_teams_codegen_registration_naming.cpp`
- Purpose: focused naming test ensuring `target teams` outlined-function names remain stable when regions appear in a normal function and inside a lambda nested under `parallel`.
- Important configuration: host and device codegen paths for `powerpc64le` and `i386`, plus PCH coverage; `-fopenmp-simd` variants assert no OpenMP runtime/offload emission.
- Important symbols: `nested(int)` contains one direct `target teams` region and one inside lambda `F` under `#pragma omp parallel`; FileCheck captures `[[NNAME]]`, lambda wrapper `[[LNAME]]`, parallel helper `[[PNAME]]`, and two line-based target region names.
- IR expectations: host checks ensure calls from `nested` and the parallel helper reach `__omp_offloading_<fileid>_<function>_l<line>` symbols; device checks ensure matching target-side definitions; metadata must contain exactly two `!omp_offload.info` entries keyed by the same enclosing function name but different line numbers.
- Dependencies/integration: exercises the interaction between AST context naming, lambda codegen, parallel outlining, and offload-entry metadata generation.
- Risks: sensitive to naming policy, mangling, and line-number movement; any refactor in lambda outlining or metadata naming can require synchronized FileCheck updates.
- Study notes: the key behavior is that nested/lambda-contained target regions are named from the enclosing function identity plus source line, not from anonymous lambda-only identities.

## `sources/llvm-project/clang/test/OpenMP/target_teams_default_messages.cpp`
- Purpose: parser/semantic diagnostics test for the `default(...)` clause on `#pragma omp target teams`.
- Important configuration: runs under default OpenMP, `-fopenmp-simd`, and OpenMP 5.0 with `OMP50`; warnings enabled with `-Wuninitialized`.
- Important symbols: `main` contains intentionally malformed clauses (`default`, `default(`, duplicate `default`, bad identifier `x`) and semantic checks for `default(none)` requiring explicit data-sharing on `argc`.
- Version-specific behavior: under `OMP50`, `default(firstprivate)` and `default(private)` are expected to error because those attributes require OpenMP 5.1+.
- Dependencies/integration: covers parser recovery, clause duplication detection, data-sharing diagnostics, and version-gated semantic validation in Sema OpenMP.
- Risks: diagnostic wording and version thresholds are exact-match sensitive; small parser message changes can break the test.
- Study notes: this file is a pure diagnostics harness; the nested `parallel default(shared)` case confirms outer `target teams default(none)` still governs variable-sharing requirements.

## `sources/llvm-project/clang/test/OpenMP/target_teams_defaultmap_messages.cpp`
- Purpose: diagnostics test for `defaultmap(...)` parsing across OpenMP 4.5, 5.0, 5.1, and 5.2 on `target teams`.
- Important configuration: four versioned RUN sets use different verify prefixes (`expected`, `omp45`, `omp5`, `omp51`, `omp52`) to encode evolving accepted keywords and error text.
- Important symbols: templated `tmain` and non-template `main` duplicate the same malformed clause patterns so both dependent and non-dependent contexts are covered.
- Clause coverage: invalid empty/malformed forms, missing `:`, missing map category, invalid ordering of modifier/category, and version-specific acceptance of categories like `all` and modifiers like `present`.
- Dependencies/integration: validates parser and semantic tables for `defaultmap` grammar evolution; template instantiation ensures diagnostics remain correct when expressions are dependent.
- Risks: very brittle to spec-driven wording changes and grammar updates; duplicated blocks make maintenance noisy but improve coverage symmetry.
- Study notes: useful as a compact map of how `defaultmap` syntax changed from 4.5’s narrow `tofrom:scalar` expectations to the richer 5.x forms.

## `sources/llvm-project/clang/test/OpenMP/target_teams_depend_codegen.cpp`
- Purpose: codegen test for `depend(...)`, `nowait`, `if`, and `device(...)` handling on `target teams`, with both host-side task construction and target-side outlined entry generation.
- Important configuration: host and target-device runs for 32-bit and 64-bit triples, PCH coverage, and `-Wno-vla` because VLAs (`bn`, `cn`) are intentionally used; SIMD-only runs assert no runtime/offload lowering.
- Important symbols: template `TT<tx,ty>` supplies an aggregate mapping case; `foo(int n)` has three target regions covering `depend(in/out/inout)`, `nowait`, `if(a)`, `firstprivate(global)`, static locals, VLA/array-section dependencies, and explicit device selection via `global + a`.
- IR expectations: checks target runtime calls such as `__kmpc_omp_task_alloc`, `__kmpc_omp_target_task_alloc`, `__kmpc_omp_task_with_deps`, `__kmpc_omp_taskwait_deps_51`, and `__tgt_target_kernel`; verifies different task record sizes on 32/64-bit, constructed depend-info arrays, fallback host execution paths, and helper outlined functions `[[HVT0]]`, `[[HVT1]]`, `[[HVT2]]`.
- Dependencies/integration: exercises Sema-to-CodeGen lowering for OpenMP task dependency ABI, target task packaging, base-pointer/pointer arrays for mapping, and fallback host execution when offload fails or `if(0)` disables it.
- Risks: highly coupled to runtime ABI structure sizes, field ordering, and exact lowering strategy; architecture-specific checks make it sensitive to pointer-size or ABI refactors.
- Study notes: this file is one of the better references for how `target teams` is implemented as task-based runtime work on the host, including the split between synchronous fallback and asynchronous target-task submission.

## `sources/llvm-project/clang/test/OpenMP/target_teams_depend_messages.cpp`
- Purpose: diagnostics coverage for `depend(...)` on `target teams`, including grammar errors, invalid dependence objects, array-section rules, and OpenMP-version-specific accepted keywords.
- Important configuration: runs under OpenMP 4.5, 5.0, and 5.1 for both `-fopenmp` and `-fopenmp-simd`, with multiple verify prefixes (`omp4`, `omp5`, `omp51`).
- Important symbols: `foobool`, incomplete type `S1`, custom `vector` with `operator[]`, vector type `V`, and deliberately bad `arr = x` initialization create diverse invalid operand forms.
- Clause coverage: missing parentheses/colons, unsupported kinds like `source`, malformed comma usage, non-lvalues, incomplete types, assignments in dependence expressions, array-section syntax errors, negative/zero lengths, nested sections, unknown-bound arrays, and valid complex section cases like `argv[ : argc][1 : argc - 1]`.
- Dependencies/integration: targets the OpenMP parser plus semantic checks for addressability, array-section inference, and versioned dependence-kind tables.
- Risks: exact error strings and parsing recovery paths are intentionally pinned; changes in diagnostics policy can cause broad churn.
- Study notes: this file is valuable for understanding what Clang considers a legal dependence locator versus merely an expression, especially around array shaping and lvalue requirements.

## `sources/llvm-project/clang/test/OpenMP/target_teams_device_messages.cpp`
- Purpose: diagnostics test for the `device(...)` clause on `target teams`.
- Important configuration: runs only for `x86_64-apple-macos10.7.0` with OpenMP 5.2, under both `-fopenmp` and `-fopenmp-simd`.
- Important symbols: `main` uses `argc`, `argv`, uninitialized `z`, and incomplete type `S1` to trigger type/value diagnostics.
- Clause coverage: missing parentheses, empty expression, unmatched `)`, duplicate `device` clauses, non-integral expressions (`char *`, `double`), invalid type name operand, negative integer validation, and acceptance of the special values `omp_invalid_device` (`-2`) and `omp_initial_device` (`-1`).
- Dependencies/integration: validates parser behavior plus semantic checks that the clause expression is an integral or unscoped enum and within the allowed special-value domain.
- Risks: message text and accepted special constants are specification-sensitive; the unsigned negative literal case (`-10u`) implicitly checks constant-folding semantics without documenting the exact expected result.
- Study notes: compact reference for the device-clause value rules, especially the exception for `-1` and `-2`.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_ast_print.cpp`
- Purpose: AST printer regression test for `#pragma omp target teams distribute`, ensuring normalized pretty-print output after parsing and PCH replay.
- Important configuration: runs with `-ast-print` and `-Wno-openmp-mapping` for both `-fopenmp` and `-fopenmp-simd`; expected no diagnostics.
- Important symbols: allocator handle declarations plus standard allocator globals support `allocate(...)` and `uses_allocators(...)`; `S`, template base `S7<T>`, derived `S8`, templated `tmain`, and `main` exercise clause printing in templates, inheritance, member access, and ordinary loops.
- Print expectations: checks canonical rendering of `private`, `firstprivate`, `shared`, `reduction`, `collapse`, `num_teams`, `thread_limit`, `allocate`, `uses_allocators`, and member expressions like `private(this->a)` / `private(this->S::a)`; also verifies loop bodies and spacing normalization.
- Dependencies/integration: tied to Clang AST printing and pragma clause canonicalization rather than codegen; PCH runs ensure the printed form survives serialization/deserialization.
- Risks: fragile to formatting policy changes, whitespace tweaks, and how dependent member references are canonicalized in the printer.
- Study notes: strong source for how Clang chooses to pretty-print OpenMP clauses, especially rewriting shorthand member references into explicit `this->...` forms.
