## `sources/llvm-project/clang/test/OpenMP/target_parallel_num_threads_strict_codegen.cpp`
- Purpose: IR/codegen regression test for OpenMP 6.0 `num_threads(strict: ...)` on `parallel` and `target parallel`, covering host emission, device emission, PCH reuse, and `-fopenmp-simd` no-runtime behavior.
- Important symbols/configuration: `ftemplate`, `fstatic`, `S1::r1`, and `bar` exercise constant, variable, expression, and templated thread counts; RUN lines split PPC64LE vs i386 and host vs `-fopenmp-is-target-device`.
- Dependencies/integration: verifies lowering to `__kmpc_push_num_threads_strict`, `__kmpc_fork_call`, `__tgt_target_kernel`, offload descriptors, and host fallback stubs; device-side checks also validate context packing/unpacking from host IR.
- Risks/study notes: extremely brittle by design because checks depend on emitted IR shape, pointer width, region line numbers, and runtime ABI details; useful study points are severity/message encoding in `__kmpc_push_num_threads_strict` calls and the contrast between ordinary host IR, offload launch IR, and target-device context-based entrypoints.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_num_threads_strict_messages.cpp`
- Purpose: diagnostic test for GPUs where `strict` on `num_threads` is parsed but warned as unsupported and ignored on target device compilation.
- Important symbols/configuration: `F1`/`F2`/`F3` macros isolate member-function, `target parallel`, and template cases; `TARGET` gates device-only expected warnings.
- Dependencies/integration: RUN lines build host bitcode first, then compile AMDGCN and SPIR-V target-device IR using `-fopenmp-host-ir-file-path`, so the test covers both target backends through the same source patterns.
- Risks/study notes: warning text is the contract here, so wording changes will break the test; this file is a good map of where semantic support diverges between generic OpenMP parsing and GPU backend/runtime capability.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_private_messages.cpp`
- Purpose: semantic validation for `#pragma omp target parallel private(...)`, mostly negative cases around clause syntax and data-sharing legality.
- Important symbols/configuration: uses incomplete `S1`, const globals, threadprivate vars, private constructors in `S4`/`S5`, references, arrays, `allocate(...)`, and a function template `foomain` to force duplicate diagnostics in instantiated code.
- Dependencies/integration: relies on Clang `-verify` comments, OpenMP allocator predefined handles, and interaction rules between `private`, `shared`, `firstprivate`, `threadprivate`, and `target parallel`.
- Risks/study notes: dense expected-note choreography makes this fragile; the useful study angle is the matrix of what makes a variable non-privatizable on target parallel: incomplete type, constness, threadprivate storage, inaccessible constructors, or conflicting data-sharing clauses.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_proc_bind_messages.cpp`
- Purpose: parser/semantic test for `proc_bind` on `target parallel`, including OpenMP-version-specific accepted keywords.
- Important symbols/configuration: RUN lines distinguish OpenMP 5.0 vs 5.1 verification prefixes; accepted forms are `master/close/spread` in 5.0 and `primary` added in 5.1.
- Dependencies/integration: validates clause parsing only, including duplicate-clause rejection and malformed-parenthesis handling; no codegen content.
- Risks/study notes: this is version-gated behavior, so spec wording or keyword set changes will require dual-prefix maintenance; good reference for how Clang encodes evolving OpenMP grammar in one file.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_reduction_messages.cpp`
- Purpose: comprehensive semantic test for `target parallel reduction(...)` across OpenMP 4.5, 5.0, 5.2, and 6.0, plus `-fopenmp-simd`.
- Important symbols/configuration: mixes arithmetic, user-defined types, overloaded operators, const/reference cases, threadprivate symbols, array references, `min/max`, deprecated `-` reductions, `task` modifier misuse, and template instantiations via `tmain<T>`.
- Dependencies/integration: relies on `-verify` with version-specific prefixes and on OpenMP runtime concepts like `uses_allocators`; the file probes both language rules and spec-version drift.
- Risks/study notes: high-maintenance because one pragma often expects multiple errors and warnings that differ by version; the main study value is the reduction eligibility matrix: operator availability/access, arithmetic restrictions for `min/max`, non-const requirement, same-object-across-threads rule, and threadprivate exclusion.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_reduction_task_codegen.cpp`
- Purpose: codegen test for `target parallel reduction(task, +: ...)` with both scalar and array-section reductions, plus an inner `task in_reduction`.
- Important symbols/configuration: `main` reduces `argc` and `argv[0:10][0:argc]`; checks cover task allocation, reduction descriptor arrays, init/combine callbacks (`.red_init`, `.red_comb`), task-private mapping, and outlined reduction function emission.
- Dependencies/integration: exercises OpenMP runtime hooks such as `__kmpc_taskred_modifier_init`, `__kmpc_omp_task_alloc`, `__kmpc_task_reduction_get_th_data`, `__kmpc_reduce_nowait`, and atomic fallback paths for reduction combination.
- Risks/study notes: this is ABI-sensitive and tightly coupled to current lowering strategy for VLA-sized array sections and task reductions; it is a strong study file for understanding how Clang materializes reduction metadata and firstprivate copies for nested tasking inside a target-parallel region.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_shared_messages.cpp`
- Purpose: semantic test for `shared(...)` on `target parallel`, focused on syntax and clause-conflict rules rather than lowering.
- Important symbols/configuration: uses incomplete `S1`, const globals/arrays, class objects, threadprivate variables (`h`, `B::x`), and conflicting `private/shared` or `firstprivate/shared` combinations.
- Dependencies/integration: pure `-verify` coverage of OpenMP data-sharing semantics on the combined `target parallel` directive.
- Risks/study notes: simpler than the private/reduction files but still note-driven; the core rule set demonstrated is that `shared` accepts many ordinary objects, but rejects threadprivate storage and variables already fixed as `private` or `firstprivate`.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_tl_codegen.cpp`
- Purpose: regression test that `thread_limit` on `target parallel` is applied in the generated task entry before the offloading function runs.
- Important symbols/configuration: single function `thread_limit_target_parallel()` with OpenMP 5.1, and checks around `.omp_task_entry.` plus `__kmpc_set_thread_limit(..., 2)`.
- Dependencies/integration: validates host-side task-based offload launching, not device kernel contents; the target outlined region itself is empty, making ordering the main assertion.
- Risks/study notes: brittle to task-lowering refactors because the test encodes exact sequencing; useful study point is that `target parallel` here is launched through an OpenMP task wrapper rather than direct inline execution.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_uses_allocators_codegen.cpp`
- Purpose: host codegen test for `uses_allocators` on `target parallel`, especially allocator creation from traits and cleanup on region exit.
- Important symbols/configuration: defines the allocator handle/trait enums locally, then in `foo()` uses `uses_allocators(omp_null_allocator, omp_thread_mem_alloc, my_allocator(traits))`.
- Dependencies/integration: checks mapping of the `traits` array as firstprivate-like data into the target region and verifies runtime calls to `__kmpc_init_allocator` and `__kmpc_destroy_allocator`.
- Risks/study notes: ABI-oriented and sensitive to map-type constants and runtime API shape; the useful takeaway is that custom allocator handles can be synthesized inside the outlined region from transferred trait metadata rather than passed as prebuilt runtime objects.

## `sources/llvm-project/clang/test/OpenMP/target_private_codegen.cpp`
- Purpose: target-device codegen test for `private(...)` on `target`, including scalars, fixed arrays, VLAs, structs, member functions, templates, and 32/64-bit targets.
- Important symbols/configuration: `foo`, `ftemplate`, `fstatic`, `S1::r1`, and `bar` drive cases; checks focus on local allocas for private copies, VLA stack save/restore, and use of those private instances inside the outlined target regions.
- Dependencies/integration: target-side only, with host bitcode supplied via `-fopenmp-host-ir-file-path`; `-fopenmp-simd` runs ensure no OpenMP runtime/offload calls are emitted.
- Risks/study notes: line-by-line IR matching is vulnerable to layout changes, especially around VLA lowering; the key study point is that `private` on `target` becomes region-local storage without host initialization, even for member code and multidimensional VLAs.

## `sources/llvm-project/clang/test/OpenMP/target_private_messages.cpp`
- Purpose: semantic test for `private(...)` on plain `target`, including class-member expressions, allocator clauses, threadprivate interactions, and map/private conflicts.
- Important symbols/configuration: constructors/operators in `S4`-`S7` deliberately test `private(a)`, `private(this->a)`, invalid `private(s.a)`, `private(T::a)`, and warnings for non-trivially-copyable mapping; templates force instantiation coverage.
- Dependencies/integration: depends on `#pragma omp requires dynamic_allocators`, predefined allocator handles, and `-verify` diagnostics for both parser and semantic stages.
- Risks/study notes: this file shows the boundary between acceptable current-class member privatization and rejected arbitrary member expressions; it also captures a specific rule that a variable cannot be both `map`ped and `private` on `target`.

## `sources/llvm-project/clang/test/OpenMP/target_simd_aligned_messages.cpp`
- Purpose: semantic and parser test for `aligned(...)` on `target simd`, including namespace qualification, alignment-expression validation, and template/value-dependent cases.
- Important symbols/configuration: `test_aligned_colons` stresses `:` vs `::` parsing, `test_template` and `test_warn` cover nonpositive alignment constants, and `foomain`/`main` exercise invalid variable kinds, references, and non-power-of-two warnings.
- Dependencies/integration: pure front-end diagnostic coverage with `-verify`; it uses OpenMP’s aligned-clause requirement that list items be pointer/array-like and the alignment be a positive integral constant expression.
- Risks/study notes: parser diagnostics here are sensitive to exact tokenization around nested-name specifiers; this is a useful study file for separating three failure classes: bad clause syntax, bad aligned object category, and bad alignment expression/value.
