## `sources/llvm-project/clang/test/OpenMP/target_enter_data_codegen.cpp`
Purpose: FileCheck-based codegen coverage for `#pragma omp target enter data` lowering on host, with separate `CK1..CK5` blocks for plain mapping, `present`, struct-member section mapping, no-target-device cases, and host-vs-target-device compilation behavior.

Important symbols/configuration: `ST<T>`/`STT<T>`, globals `gb` and `gc`, VLA `lb[arg]`, and constant check vars like `SIZE00`, `MTYPE04`, `KMP_TASK_T_WITH_PRIVATES`. `RUN` lines exercise `-fopenmp` vs `-fopenmp-simd`, PPC64LE vs i386, PCH reuse, and for `CK4` also `-fopenmp-is-target-device` with a host IR file. Core runtime entry points checked are `__kmpc_omp_target_task_alloc`, `__kmpc_omp_task`, `__tgt_target_data_begin_mapper`, and `__tgt_target_data_begin_nowait_mapper`.

Dependencies/integration role: This is tightly coupled to Clang OpenMP codegen, target task lowering, map-type flag encoding, and target/host split compilation. The `SIMD-ONLY` checks ensure OpenMP SIMD mode emits no offloading/runtime calls.

Risks/study notes: Many checks depend on ABI-sensitive layout differences (`KMP_PRIVATES_T` order differs on 32/64-bit), numeric map-type bitmasks (`1025`, `1029`, `0x4000`, `0x1001`, `0x1405`), and exact attach lowering for pointer members like `gb.b[:3]`. Good file to study task-based lowering of `nowait`, `present/always/close` bit composition, and the special “no target devices” / target-device-side suppression behavior.

## `sources/llvm-project/clang/test/OpenMP/target_enter_data_depend_codegen.cpp`
Purpose: Verifies codegen for `target enter data` with `depend(...)` clauses, including asynchronous task allocation, explicit dependence objects, and immediate execution paths for conditional tasks.

Important symbols/configuration: Reuses `ST<T>`, `gb`, `gc`, and introduces `%struct.kmp_depend_info` checks plus stack allocations for dependence arrays of sizes 1, 3, 4, and 5. Key runtime calls are `__kmpc_omp_target_task_alloc`, `__kmpc_omp_task_with_deps`, `__kmpc_omp_taskwait_deps_51`, `__kmpc_omp_task_begin_if0`, and `__tgt_target_data_begin*_mapper`.

Dependencies/integration role: Covers the boundary between OpenMP semantic dependence info and runtime ABI layout. It checks both simple scalars and array-section dependence expressions, including VLA sizing and pointer-attachment mapping for `gb.b[:3]`.

Risks/study notes: The file is sensitive to exact dependence attribute values (`i8 1` vs `i8 3`), capture layout, and host ABI size differences. It is especially useful for understanding how `nowait depend(...)` becomes a target task and how non-`nowait` paths may force `taskwait_deps_51` plus inline `if0` execution.

## `sources/llvm-project/clang/test/OpenMP/target_enter_data_depend_messages.cpp`
Purpose: Negative parser/sema coverage for `depend` on `target enter data` across OpenMP 4.5, 5.0, and 5.1.

Important symbols/configuration: Uses duplicated cases in both `tmain` and `main` to validate template instantiation diagnostics as well as non-template behavior. The test exercises malformed clause syntax, wrong dependence kinds, non-lvalues, invalid array sections, vector elements, undeclared/incomplete types, and version-specific accepted keywords (`depobj`, `inoutset`).

Dependencies/integration role: This guards Sema diagnostics and standard-version gating rather than codegen. `-verify=expected,omp4/omp5/omp51` encodes different wording/acceptance rules by spec version.

Risks/study notes: Diagnostic text is intentionally exact and brittle. Useful for studying which expressions count as valid depend operands in Clang, especially the distinction between addressable lvalues, array sections, and invalid shaped/vector expressions.

## `sources/llvm-project/clang/test/OpenMP/target_enter_data_device_messages.cpp`
Purpose: Diagnostic coverage for the `device(...)` clause on `target enter data` under OpenMP 5.2.

Important symbols/configuration: Cases cover missing parentheses, empty expressions, duplicate `device` clauses, non-integral expressions, incomplete type `S1`, and special accepted constants `-1`/`-2` (`omp_initial_device` / `omp_invalid_device`). It also rejects invalid syntax like `device_num:`.

Dependencies/integration role: This is a pure Sema/parser test for clause validation. It confirms `device` expects an integral/unscoped enum expression and only one instance per directive.

Risks/study notes: The accepted negative values are semantically significant and easy to regress. The file is a compact reference for how strictly Clang parses `device` on data-movement directives.

## `sources/llvm-project/clang/test/OpenMP/target_enter_data_if_messages.cpp`
Purpose: Diagnostic coverage for `if(...)` on `target enter data`, including plain conditions and directive-name modifiers.

Important symbols/configuration: Tests missing/empty expressions, duplicate `if` clauses, incomplete type operands, malformed assignments, and the only allowed modifier form `if(target enter data: ...)`. It also intentionally triggers an uninitialized-warning case in `xxx`.

Dependencies/integration role: Guards parser and Sema handling of OpenMP clause modifiers and duplicate-clause rules. The `-verify` expectations distinguish allowed modifier names from rejected ones such as `target data` or `for`.

Risks/study notes: This test is very syntax-driven; minor parser wording changes will break it. Useful for learning the directive-name-modifier rule: once a directive-name-specific `if` is present, an additional generic `if` is rejected.

## `sources/llvm-project/clang/test/OpenMP/target_enter_data_map_messages.c`
Purpose: Validates `map(...)` requirements and restrictions for `target enter data` in both C and C++ frontends, with and without OpenMP extensions.

Important symbols/configuration: The file checks that at least one `map` clause is required, that a map type is mandatory, and that only `alloc`/`to`-family forms are permitted here while `tofrom`, `from`, `release`, and `delete` are rejected. It also checks modifier restrictions, especially rejection of `ompx_hold` even when extensions are enabled.

Dependencies/integration role: This is a Sema policy test for directive-specific map-type legality, not a lowering test. Dual-language `RUN` lines ensure consistent behavior in C and C++ parsing.

Risks/study notes: The spec-vs-extension split is encoded directly in diagnostics. Good reference for the directive-specific subset of legal map types and modifiers on `target enter data`.

## `sources/llvm-project/clang/test/OpenMP/target_enter_data_nowait_messages.cpp`
Purpose: Diagnostics for `nowait` placement and syntax on `target enter data`, with behavior split between OpenMP 5.2-and-earlier and 6.0.

Important symbols/configuration: Cases include illegal directive word order, bogus `nowait(...)` forms, duplicate `nowait`, and interaction with other clauses like `device`. The verify prefixes distinguish earlier behavior as “extra tokens ignored” versus OpenMP 6.0 parsing `nowait(...)` as an error.

Dependencies/integration role: Protects parser evolution and clause grammar changes across spec versions. It also checks the newer diagnostic spelling that canonicalizes the directive name as `target_enter_data`.

Risks/study notes: Versioned diagnostics make this file easy to break during parser refactors. Study it for how clause-tokenization changed in OpenMP 6.0.

## `sources/llvm-project/clang/test/OpenMP/target_exceptions_messages.cpp`
Purpose: Checks how OpenMP target/device compilation diagnoses unsupported C++ exception handling on NVPTX, AMDGCN, and SPIR-V targets.

Important symbols/configuration: `TemplateClass`, `S`, `FA`, `baz*`, function pointers `A/B/C/D`, and `declare target` regions are used to force throws/catches through constructors, recursion, template instantiation, and indirect references. Host compilations emit host-only diagnostics; device compilations emit warnings like “throw is assumed to be never reached” and “catch block is ignored”.

Dependencies/integration role: This is a target-device semantic test driven by paired host/device `RUN` lines using `-fopenmp-is-target-device` plus a host IR file. It validates diagnostic emission without requiring actual runtime offload execution.

Risks/study notes: The file intentionally exercises recursive call graphs and deferred diagnostic emission (`E = (long)&E`) to avoid infinite-recursion bugs in the diagnostic walker. It is a strong reference for what Clang currently permits syntactically but downgrades semantically on exception-less device targets.

## `sources/llvm-project/clang/test/OpenMP/target_exit_data_ast_print.cpp`
Purpose: Verifies AST pretty-printing for `#pragma omp target exit data` across templates, specializations, and many clause orderings.

Important symbols/configuration: `tmain<T,C>` and `main` use `map(from:)`, `map(release:)`, `map(delete:)`, `always`, `nowait`, `depend`, and `if(target exit data: ...)`. `CHECK` lines assert the normalized pragma spelling and clause formatting emitted by `-ast-print`.

Dependencies/integration role: This is an AST printer regression test rather than codegen or diagnostics. It ensures source round-tripping and canonical clause ordering survive PCH and template instantiation.

Risks/study notes: Formatting is exact, including spacing and comma elision (`x[0:10],c`). Useful for seeing Clang’s canonical printed order for `nowait`, `depend`, `if`, and multiple `map` clauses.

## `sources/llvm-project/clang/test/OpenMP/target_exit_data_ast_print_openmp52.cpp`
Purpose: Narrow AST-printer coverage for the OpenMP 5.2 default map-type behavior on `target exit data`.

Important symbols/configuration: The test uses `map(i_def)` / `map(a_def)` / `map(b_def)` and checks they print back as `map(from: ...)`. It also keeps explicit `map(from: ...)` cases alongside the defaulted ones.

Dependencies/integration role: Protects spec-version-dependent pretty-printing logic for implicit map-type insertion. PCH reuse is included to ensure the behavior survives serialization.

Risks/study notes: The key semantic encoded here is that bare `map(var)` on `target exit data` is normalized to `from` in OpenMP 5.2. This is a small but important versioned behavior change.

## `sources/llvm-project/clang/test/OpenMP/target_exit_data_codegen.cpp`
Purpose: FileCheck-based host codegen coverage for `#pragma omp target exit data`, mirroring the enter-data test but checking `end`/unmapping semantics.

Important symbols/configuration: `CK1..CK4` cover `from`, `release`, `delete`, `always`, `close`, `nowait`, member-section mapping, no-target-device behavior, and struct member access via `ST<T>` / `STT<T>`. It checks `__tgt_target_data_end_mapper`, `__tgt_target_data_end_nowait_mapper`, and target-task allocation paths for `nowait`.

Dependencies/integration role: Validates OpenMP exit-data lowering, map-type bit encodings (`2`, `6`, `1026`, `1030`, `0x404`), and ABI-dependent private-struct layout across 32/64-bit hosts. `SIMD-ONLY` blocks again ensure no runtime emission in `-fopenmp-simd` mode.

Risks/study notes: Pointer-section lowering differs from enter-data because `release/delete/from` do not use attach in the same way. Good study file for seeing how exit-data converts to `end_mapper` calls and how `nowait` becomes a target task wrapper.

## `sources/llvm-project/clang/test/OpenMP/target_exit_data_depend_codegen.cpp`
Purpose: Verifies `target exit data` lowering when `depend(...)` is present, including deferred task creation and dependence-array construction.

Important symbols/configuration: Reuses `%struct.kmp_depend_info`, `ST<T>`, globals `gb/gc`, and VLA `lb[arg]`. The test checks `__kmpc_omp_target_task_alloc`, `__kmpc_omp_task_with_deps`, `__kmpc_omp_taskwait_deps_51`, and `__tgt_target_data_end*_mapper`, with map-type constants adjusted for exit semantics (`2`, `8`, etc.).

Dependencies/integration role: Covers the same runtime ABI surface as the enter-data depend test, but against `end_mapper` calls and exit-data map types like `delete` and `from`. It also checks inline-if0 execution paths when the directive is conditional.

Risks/study notes: Exact dependence object construction is verbose and target-size-sensitive, so this file is vulnerable to harmless IR shape churn. It is still one of the clearest visible references for how exit-data dependence edges are materialized before runtime calls.

## `sources/llvm-project/clang/test/OpenMP/target_exit_data_depend_messages.cpp`
Purpose: Negative parser/sema coverage for `depend` on `target exit data`, parallel to the enter-data diagnostic file.

Important symbols/configuration: Uses template and non-template paths, invalid syntax, invalid operands, malformed array sections, incomplete types, and version-dependent expected wording for OpenMP 4.5/5.0/5.1. It also includes map-clause misuse cases such as non-lvalue `map(from : foobool(argc))`.

Dependencies/integration role: Ensures Clang enforces both `depend` rules and exit-data-specific map requirements. Template instantiation notes make sure delayed diagnostics are preserved through generic code.

Risks/study notes: This file mixes map-clause and depend-clause failures, so failures may shift if parser recovery changes. Useful for comparing operand validity rules between `map(from: ...)` and `depend(in/out/...)`.

## `sources/llvm-project/clang/test/OpenMP/target_exit_data_device_messages.cpp`
Purpose: Diagnostic coverage for `device(...)` on `target exit data`.

Important symbols/configuration: It mirrors the enter-data device test: missing parens, bad types, duplicate clauses, incomplete type `S1`, accepted `-1/-2`, and rejection of extra syntax like `ancestor:`. Expressions like `-10u + z` are accepted because they are integral.

Dependencies/integration role: Pure clause-validation test for Sema. It ensures directive-specific duplicate-clause and type-check rules are consistent on exit-data.

Risks/study notes: The interesting edge is that only the value category/type is checked here; semantic runtime validity of arbitrary integral expressions is not the subject. Good minimal file for device-clause rules on exit-data.

## `sources/llvm-project/clang/test/OpenMP/target_exit_data_if_messages.cpp`
Purpose: Diagnostic coverage for `if(...)` on `target exit data`, including allowed and forbidden directive-name modifiers.

Important symbols/configuration: Tests uninitialized condition warnings, bad syntax, duplicate `if`, invalid type operands, malformed assignment expressions, and acceptance of `if(target exit data : argc)`. It rejects modifiers such as `target data` and `for`.

Dependencies/integration role: Guards the parser and Sema logic for `if` on exit-data directives. The behavior closely parallels the enter-data case but with exit-data-specific allowed modifier spelling.

Risks/study notes: This file is highly diagnostic-string-sensitive. It is the quickest source here for understanding how directive-name-modified `if` clauses interact with generic `if` clauses on `target exit data`.

## `sources/llvm-project/clang/test/OpenMP/target_exit_data_map_messages.c`
Purpose: Validates legal `map(...)` forms on `target exit data` in C and C++, with extension and non-extension modes.

Important symbols/configuration: Checks that at least one map clause is required, that `map(r)` without type is rejected, and that only `from`, `release`, and `delete` are accepted here while `tofrom`, `alloc`, and `to` are rejected. It also rejects `ompx_hold` as an invalid modifier for this directive.

Dependencies/integration role: Sema policy test for directive-specific map-type restrictions. Dual-language and extension-mode runs ensure consistent parsing and diagnostic wording.

Risks/study notes: This complements the enter-data map test by defining the exit-data legal set. The contrast between accepted `delete/release` and rejected `alloc/to` is the core study point.

## `sources/llvm-project/clang/test/OpenMP/target_exit_data_nowait_messages.cpp`
Purpose: Diagnostics for `nowait` syntax and placement on `target exit data`, with versioned expectations for OpenMP 5.1/5.2 vs 6.0.

Important symbols/configuration: Covers invalid directive word order, bogus `nowait(...)` spellings, interaction with `device`, undeclared identifier handling in `nowait(S1)`, and duplicate `nowait` clauses. The `RUN` lines separate earlier “ignored extra tokens” behavior from OpenMP 6.0’s stricter parsing.

Dependencies/integration role: This is parser-compatibility coverage for evolving clause grammar. It also checks the newer directive spelling in diagnostics: `target_exit_data`.

Risks/study notes: Like the enter-data counterpart, the main fragility is exact diagnostic wording across spec versions. Useful if studying OpenMP 6.0 parser tightening around formerly token-ignored clause forms.
