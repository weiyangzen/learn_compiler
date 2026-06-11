## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_lastprivate_codegen.cpp`
- Purpose: codegen regression for `#pragma omp target teams distribute lastprivate(...)`, covering host fallback and device outlining for both `LAMBDA` and non-`LAMBDA` paths, plus PCH reuse and `-fopenmp-simd` “no runtime calls” checks.
- Important symbols/config: template `S<T>` and `tmain<T>()`; `main()` has a lambda case over `g/g1/svar/sfvar` and a structured-data case over `t_var`, `vec`, `s_arr`, `var`; `CHECK1/CHECK3` validate 64-bit vs 32-bit ABI details, while `CHECK9/CHECK11` validate explicit offload packaging through `__tgt_target_kernel`.
- Dependencies/integration: tied to Clang OpenMP lowering, LLVM IR shape, `__kmpc_fork_teams`, `__kmpc_for_static_init_4`, `__tgt_target_kernel`, `__omp_offloading_*` entrypoints, `__tgt_kernel_arguments`, and emitted ctor/dtor/memcpy patterns for class/array lastprivate handling.
- Risks/study notes: this is brittle by design because it asserts exact IR/ABI details like pointer width, alignment, lastprivate copy-back order, fallback entry signatures, and constructor/destructor emission; useful study points are how scalar vs aggregate lastprivate variables are privatized, how references become pointers, and how offload map tables are assembled differently on PPC64LE vs i386.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_lastprivate_messages.cpp`
- Purpose: semantic diagnostics test for `lastprivate` on `target teams distribute`, with versioned behavior for OpenMP 4.5 vs 5.1 and both full OpenMP and `-fopenmp-simd`.
- Important symbols/config: negative examples use incomplete `S1`, const/static/threadprivate cases (`a`, `b`, `c`, `d`, `f`, `h`, `A::x/B::x`), access-control traps in `S3/S4/S5/S6`, reference `j`, allocator clauses, and template instantiation in `foomain<I,C>`.
- Dependencies/integration: exercises parser/sema interactions between clause parsing, data-sharing analysis, copy/assignment requirements for class types, `threadprivate`, allocator rules, and versioned diagnostics such as `allocator must be specified in the 'uses_allocators' clause`.
- Risks/study notes: good map of OpenMP front-end policy boundaries around “addressable variable” vs expression, const/mutable distinctions, interaction with `private/firstprivate/lastprivate`, and how template instantiation preserves expected diagnostic locations.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_loop_messages.cpp`
- Purpose: canonical-loop and control-flow diagnostics for `target teams distribute`, especially iteration-space validation, iterator support, exception/control-flow restrictions, and clause conflicts.
- Important symbols/config: `test_iteration_spaces()` covers integer, floating, pointer, reference, malformed init/cond/incr, signedness/step-direction, `collapse`, and `threadprivate`; iterator coverage uses `Iter0`, `Iter1`, `GoodIter`, `std::iterator_traits`, plus templates `TC<IT,ST>` and `dotest_gt`.
- Dependencies/integration: targets the OpenMP loop canonicalization logic in Clang sema, operator overloading/iterator difference analysis, OpenMP 4 vs 5 condition rules (`!=` only in 5.x), and region control-flow checks (`break`, `return`, EH).
- Risks/study notes: dense diagnostic coverage means small wording or canonical-form changes will break it; best study angles are how Clang computes trip counts from iterator operators, why loop-step sign must match the relational condition, and how OpenMP forbids escaping the associated loop body.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_map_messages.cpp`
- Purpose: parser and semantic diagnostics for `map(...)` on `target teams distribute`, with version splits for pre-5.0, 5.0+, 5.1+, and 5.2.
- Important symbols/config: `xxx()` checks uninitialized map use; `tmain<T,I>()` and `main()` stress map-type syntax (`to/from/tofrom/alloc/release/delete`), modifiers (`always/close/mapper/present`), array sections, incomplete/const/threadprivate data, duplicate mappings, pointer-plus-section conflicts, and version-specific lvalue requirements.
- Dependencies/integration: hits clause parser, array-section bounds checking, mapper/modifier validation, OpenMP version gating, and current-construct mapping bookkeeping via nested `target data` regions.
- Risks/study notes: especially sensitive to standards evolution and diagnostic wording; strongest study topics are pre-5.0 duplicate-map restrictions, how Clang models “addressable lvalue” for map entries, and which map types are disallowed on `target teams distribute` (`delete`, `release`).

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_messages.cpp`
- Purpose: broad smoke test for directive-level diagnostics unrelated to a specific clause family: stray tokens, missing loop association, label/goto scoping, `default(none)`, forbidden `return`/`break`, and invalid clauses.
- Important symbols/config: `xxx()` checks uninitialized use inside the region; file-scope bare `#pragma omp target teams distribute` is expected-invalid; `main()` drives extra-token warnings, protected-scope label failures, `default(none)` on `argc`, and invalid `copyin(pvt)`/`ordered`.
- Dependencies/integration: exercises OpenMP parser attachment rules, branch-protected scope handling, data-sharing enforcement, and directive/clause admissibility tables.
- Risks/study notes: useful as a compact overview of “shape” errors for the directive; note that several diagnostics are warning-based recovery paths, so parser recovery behavior is part of what this file locks down.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_misc_messages.c`
- Purpose: C-mode diagnostics for general `target teams distribute` behavior, complementing the C++ tests with parser recovery, clause syntax, and basic semantic checks.
- Important symbols/config: covers top-level invalid directives, non-loop statements, protected-scope branches, extra-token recovery, malformed `collapse/private/lastprivate/firstprivate`, and a small loop-type check in `test_loop_messages()`.
- Dependencies/integration: validates C frontend handling of the directive and clause parser without C++-specific constructors/access control; still depends on OpenMP loop canonicalization and data-sharing conflict checks.
- Risks/study notes: overlaps with C++ coverage but is valuable because C diagnostics often differ subtly in wording and accepted loop-variable categories; watch the pointer-vs-integer wording difference in the final loop tests.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_nowait_messages.cpp`
- Purpose: versioned parsing test for `nowait` on `target teams distribute`, showing older recovery behavior versus stricter OpenMP 6.0 parsing.
- Important symbols/config: RUN lines distinguish `omp-52-and-earlier` from `omp-60-and-later`; `main()` feeds malformed `nowait(...)` spellings, mixed `device(...)`, expressions, assignments, ternaries, and undeclared identifiers.
- Dependencies/integration: depends on clause grammar/version tables for `nowait`, and on parser recovery rules that previously treated trailing tokens as ignored junk.
- Risks/study notes: narrow but important standards-evolution test; the key study point is that OpenMP 6.0 changes this from mostly warning-based extra-token recovery to real parse errors for argument-like `nowait(...)`.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_num_teams_messages.cpp`
- Purpose: diagnostics for `num_teams` on `target teams distribute`, including expression typing, positivity rules, duplicate clauses, and the newer multi-expression `ompx_bare` form.
- Important symbols/config: template `tmain<T,C>()` mirrors `main()`; negative cases include undeclared `T/S1`, missing parens, extra tokens, pointer-typed ternaries, negative and floating values, duplicate `num_teams`, and arity checks for both `num_teams` and `thread_limit`.
- Dependencies/integration: covers OpenMP clause parsing plus semantic validation for integral/unscoped-enum expressions and extension-specific `target teams ompx_bare` limits.
- Risks/study notes: concise reference for how Clang validates team-shaping clauses; especially notable is the separation between standard `target teams distribute` arity and the `ompx_bare` special-case allowance of up to three expressions.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_ast_print.cpp`
- Purpose: AST-printing regression for `#pragma omp target teams distribute parallel for`, ensuring pretty-print stability across OpenMP 5.0 vs 5.1, PCH replay, and `-fopenmp-simd`.
- Important symbols/config: uses `S`, template base `S7<T>`, derived `S8`, and template `tmain<T,N>()`; clauses exercised include `private`, `firstprivate`, `shared`, `reduction`, `num_teams`, `thread_limit`, `allocate`, `uses_allocators`, `collapse`, `order(concurrent)` vs `order(unconstrained: concurrent)`, and `reduction(task,+:argc)`.
- Dependencies/integration: tied to Clang AST printer normalization rather than diagnostics/codegen; `CHECK` lines verify canonical printed forms like `this->a`, spacing/comma normalization, and version-specific order-clause spelling.
- Risks/study notes: printer tests are fragile because even formatting-only AST-print changes will fail; good study material for how dependent-base members are printed in OpenMP clauses and how OpenMP 5.1 extends the `order` syntax.
