## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_private_codegen.cpp`
- Purpose: LLVM IR regression test for `#pragma omp parallel master taskloop simd private(...)`, covering normal codegen plus lambda, blocks, template, PCH, and VLA/array cases.
- Important symbols/configuration: helper template `S<T>` supplies non-trivial ctor/dtor behavior; `tmain<T>()` and `main()` build private scalars, arrays, and class objects; preprocessor modes `LAMBDA`, `BLOCKS`, `ARRAY`, `HEADER` select distinct capture/codegen paths. `SIMD-ONLY0-NOT: {{__kmpc|__tgt}}` asserts that `-fopenmp-simd` must not lower to runtime tasking.
- Dependencies: depends on Clang OpenMP lowering to emit `__kmpc_master`, `__kmpc_omp_task_alloc`, `__kmpc_taskloop`, destructor callbacks, duplicate-task init callbacks, and private-mapping helpers. Uses FileCheck heavily to pin IR layout types, task object sizes, ctor/dtor order, and capture structure contents.
- Integration role: validates that private variables for taskloop-simd are materialized in task private storage rather than shared captures, and that nested lambdas/blocks interact correctly with privatized globals/statics. Also covers array-section-like VLA/private handling in `array_func`.
- Risks: brittle against intentional IR layout/runtime ABI refactors because it checks concrete struct shapes, field positions, and allocation sizes. Template instantiations for `double` and `int` duplicate many assertions, so any lowering change can cause wide test churn.
- Study notes: focus on the `PRIVATES_*` and `KMP_TASK_*` type expectations, the separate map/dup/destructor helper functions, and the contrast between full OpenMP and `-fopenmp-simd` no-runtime behavior.

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_private_messages.cpp`
- Purpose: semantic diagnostics test for the `private` clause on `parallel master taskloop simd`.
- Important symbols/configuration: forward-declared `S1`, classes `S2`-`S7`, threadprivate `h` and `A::x`, and template `foomain` generate invalid/private-constructor/threadprivate/data-member cases. `allocate(omp_thread_mem_alloc: ...)` is used to check the warning about thread-trait allocators on this directive.
- Dependencies: relies on Clang parser/sema `-verify` annotations, not runtime codegen. Runs under both `-fopenmp` and `-fopenmp-simd`.
- Integration role: exercises parser recovery, class-member naming rules (`this->a`, `T::a`, rejecting `s.a`), incomplete-type rejection, interaction with enclosing parallel regions, references, statics, and nested directives.
- Risks: diagnostics text is tightly matched, so wording changes in parser/sema will break it. Some cases intentionally stack multiple errors/warnings on one line, which can be fragile if diagnostic ordering shifts.
- Study notes: useful for understanding what OpenMP treats as a valid “variable name or data member of current class” and how private-copy construction requirements are enforced for taskloop-simd.

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_reduction_codegen.cpp`
- Purpose: IR regression test for reductions on `parallel master taskloop simd`, including scalar, array-section, reference, VLA, and user-declared reduction cases.
- Important symbols/configuration: `struct S` plus `#pragma omp declare reduction(+:S:omp_out.a += omp_in.a) initializer(omp_priv = omp_orig)` drive non-trivial reduction lowering. `main` reduces `sum`, `c[:n]`, reference `d`, and VLA `e`.
- Dependencies: expects OpenMP runtime calls such as `__kmpc_taskgroup`, `__kmpc_taskred_init`, `__kmpc_task_reduction_get_th_data`, and generated reduction init/fini/combiner helpers. Uses `-debug-info-kind=limited` and checks emitted `DISubprogram`s for helper routines.
- Integration role: validates task-based reduction setup for a combined parallel/master/taskloop/simd construct, especially multi-item `kmp_taskred_input_t` table construction and threadprivate access for reduction temporaries.
- Risks: this is ABI-sensitive and size-sensitive; it checks exact task allocation sizes and low-level pointer arithmetic for array-section lengths. It also assumes current treatment of threadprivate-cached accesses around reduction init/fini/combiner helpers.
- Study notes: trace the four reduction descriptors in `DOTRD_INPUT_`; they correspond to scalar float, `S` array section, reference `d`, and VLA `e`, each with distinct init/fini/combiner behavior.

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_reduction_messages.cpp`
- Purpose: diagnostics coverage for `reduction(...)` on `parallel master taskloop simd` across OpenMP 4.5, 5.1, 5.2, and 6.0.
- Important symbols/configuration: uses many types (`S1`-`S7`, `S2::S2s`, threadprivate `h`, namespace alias `B::x`, references `j/p/r/q`, static `m`) to provoke reduction legality checks. Versioned `expected` prefixes distinguish behavior changes, notably deprecation/removal of `-` and restrictions on `task` modifier usage.
- Dependencies: pure parser/sema `-verify` test under both `-fopenmp` and `-fopenmp-simd`. Depends on version-specific clause rules and operator availability.
- Integration role: stress-tests reduction identifier parsing, operand category checks, const/shared/threadprivate exclusions, overloaded operator accessibility, object identity across threads, duplicate appearance rules, and incompatibility with `nogroup`.
- Risks: high maintenance because a single OpenMP spec wording or diagnostic tweak can affect many lines. Template instantiations for `int` and `float` intentionally broaden coverage but also increase note/error coupling.
- Study notes: the most important split is between “parse errors”, “type/operator legality”, and “same object in all threads” checks; the file also captures OpenMP version drift better than most single-clause tests.

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_safelen_messages.cpp`
- Purpose: diagnostics test for the `safelen` clause on `parallel master taskloop simd`.
- Important symbols/configuration: template `tmain<T,S,N,ST>` and `main` feed valid and invalid expressions into `safelen`, including non-constant expressions, negative/zero values, duplicate clauses, type names, assignments, and malformed parentheses.
- Dependencies: parser/sema only, built under C++98/C++11 and both OpenMP modes. Expected diagnostics differ slightly for old vs newer language rules around constant expressions.
- Integration role: checks that `safelen` requires a strictly positive integral constant expression and that the combined directive enforces at most one such clause.
- Risks: some test lines intentionally trigger cascaded parser and semantic errors; those are sensitive to recovery behavior. The nested malformed pragma near the end also couples clause parsing to “must be a for loop” follow-on diagnostics.
- Study notes: compare this file with the `simdlen` twin; most structure is identical, so the value is in confirming that Clang keeps the two clauses semantically parallel.

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_simdlen_messages.cpp`
- Purpose: diagnostics coverage for the `simdlen` clause on `parallel master taskloop simd`.
- Important symbols/configuration: same template harness pattern as `safelen`, with tests for missing parentheses, empty clause, non-ICE expressions, duplicate clauses, invalid identifiers, assignment expressions, and invalid template parameter `N`.
- Dependencies: parser/sema only across `-fopenmp` and `-fopenmp-simd`, C++98/C++11.
- Integration role: ensures `simdlen` obeys the same structural rules as `safelen` for this combined directive and that clause multiplicity/positivity checks fire correctly.
- Risks: duplicates a large amount of clause-parsing coverage, so parser recovery changes often require synchronized updates to both files. The final malformed directive also tests downstream statement-shape diagnostics.
- Study notes: useful as a paired regression with `safelen`; differences should be intentional, not accidental.

## `sources/llvm-project/clang/test/OpenMP/parallel_message_messages.cpp`
- Purpose: diagnostics/acceptance test for the OpenMP 6.0 `message(...)` clause on `parallel`.
- Important symbols/configuration: template `tmain` covers literals, macros, raw/wide/UTF-8 strings, variables of pointer/array type, non-string expressions, missing parentheses, multiple arguments, duplicate clauses, and interaction with other clauses like `num_threads(2)`.
- Dependencies: `-verify` under `-fopenmp` and `-fopenmp-simd` with `-fopenmp-version=60`. No codegen checks.
- Integration role: validates that Clang accepts a wide range of string-literal forms, warns-and-ignores non-string expressions, and rejects malformed syntax or duplicate `message` clauses.
- Risks: the accepted behavior for non-literal string expressions is nuanced here: `argv[0]`, `str1`, `str2`, etc. are accepted in `main`, while some template-dependent expressions warn before instantiation. This makes the test sensitive to when semantic classification happens.
- Study notes: this file is mostly parser/sema policy for a new clause; compare it with `parallel_num_threads_codegen.cpp`, where `message` is attached to `num_threads(strict: ...)` and reaches runtime codegen.

## `sources/llvm-project/clang/test/OpenMP/parallel_messages.cpp`
- Purpose: broad diagnostics test for plain `#pragma omp parallel` structure and statement semantics.
- Important symbols/configuration: checks stray top-level `parallel`, extra tokens after directive, invalid clause `ordered`, label/goto scoping, `break`/`continue` misuse inside outlined regions, `default(none)` data-sharing enforcement, forbidden `return` from a parallel region, and invalid attribute placement before a pragma.
- Dependencies: parser/sema only under `-fopenmp` and `-fopenmp-simd`. Includes a later template-heavy `parallel for default(none) if(a::b)` case to ensure normal C++ type errors still surface through OpenMP parsing.
- Integration role: serves as a general regression suite for directive placement and compound-statement handling around parallel regions, not a single clause.
- Risks: mixes OpenMP-specific and ordinary C++ diagnostics, so recovery changes can reorder or suppress expected messages. The label/goto tests are particularly sensitive to region outlining semantics.
- Study notes: useful baseline for how Clang treats `parallel` as a full structured-block construct, especially around control-flow barriers and `default(none)` capture rules.

## `sources/llvm-project/clang/test/OpenMP/parallel_num_threads_codegen.cpp`
- Purpose: IR test for `num_threads(...)` lowering on `parallel`, including OpenMP 6.0 `strict:` modifier and associated `severity/message` metadata path.
- Important symbols/configuration: template `tmain<T,C>()`, class `S` with throwing `operator char()`, and `OMP60` conditional blocks cover constant integers, converted expressions, template constants, temporary object evaluation, and strict-mode runtime calls. `STR`/`DEF_LOC_2` checks pin the source-location object used by runtime APIs.
- Dependencies: expects `__kmpc_global_thread_num`, `__kmpc_push_num_threads`, `__kmpc_push_num_threads_strict`, and `__kmpc_fork_call`. Exception-enabled runs verify that evaluating the thread-count expression respects C++ object lifetime and invoke semantics.
- Integration role: proves that Clang computes thread-count expressions before forking, lowers strict mode to the newer runtime entrypoint, and passes severity/message information as integers plus string pointer.
- Risks: tight coupling to runtime ABI naming and the numeric encoding of severity (`fatal` vs `warning`). The strict-mode checks are version-gated and can break if the runtime API or lowering contract changes.
- Study notes: follow the distinction between ordinary `push_num_threads` and `push_num_threads_strict`; the latter adds policy/severity/message operands, while the former only pushes the final integer count.

## `sources/llvm-project/clang/test/OpenMP/parallel_num_threads_messages.cpp`
- Purpose: diagnostics test for `num_threads(...)` parsing and semantics, plus OpenMP 6.0 `strict:` modifier syntax.
- Important symbols/configuration: template `tmain<T,S,N>` and `main` cover missing parentheses, empty expressions, non-integral expressions, duplicate clauses, invalid identifiers/types, macro substitution via `redef_num_threads`, and versioned `OMP60` strict-mode forms.
- Dependencies: parser/sema only under both OpenMP modes; `OMP60` expected prefixes split legacy behavior from 6.0-only syntax.
- Integration role: validates base `num_threads` requirements and the grammar for `num_threads(strict: expr)`, including unknown modifiers, missing colon, invalid values, and mixing strict/non-strict clause duplicates.
- Risks: diagnostic details for malformed modifier syntax are easy to perturb with parser changes. The macro wrapper case also relies on token-preserving clause parsing.
- Study notes: pair this with the codegen test; this file defines what is syntactically/legal input, while the codegen file proves what runtime calls valid forms produce.

## `sources/llvm-project/clang/test/OpenMP/parallel_private_codegen.cpp`
- Purpose: large IR regression for `#pragma omp parallel private(...)`, including class members, bit-fields, references, custom allocator clause, aligned storage, templates, lambdas, and blocks.
- Important symbols/configuration: `S<T>` provides trivial-looking but non-POD ctor/dtor paths; `SS` tests privatization of members `a`, bit-field `b`, and reference `c` inside constructors and nested lambdas/blocks; `SST<T>` adds `allocate(omp_large_cap_mem_alloc:a)` to exercise runtime allocation/free for private copies. `tmain<T>()` and `main()` test arrays, aligned vars, statics, and nested captures.
- Dependencies: expects `__kmpc_fork_call`, `__kmpc_alloc`, and `__kmpc_free` in full OpenMP mode, and no runtime calls in `-fopenmp-simd`. FileCheck pins generated outlined functions, constructors/destructors, lambda/block capture records, and alignment of private allocas.
- Integration role: verifies that private variables are copied as new storage in outlined regions, constructors/destructors run for class privates and arrays, reference members are re-bound through temporary storage, and allocator clauses lower to runtime allocation per thread.
- Risks: extremely brittle due to deep inspection of generated helper names, exact capture layouts for lambdas/blocks, and alignment details. It also couples OpenMP lowering to host ABI/block ABI behavior.
- Study notes: the key contrast is between ordinary outlined parallel functions, lambda-generated outlined functions, and block invoke functions; all must privatize the same logical entities differently.

## `sources/llvm-project/clang/test/OpenMP/parallel_private_messages.cpp`
- Purpose: diagnostics suite for `private(...)` on plain `parallel`.
- Important symbols/configuration: uses incomplete type `S1`, mutable/non-mutable const classes `S2`/`S3`, private-ctor classes `S4`/`S5`, threadprivate globals, namespace alias `B::x`, references, arrays, and explicit `shared`/`firstprivate` interactions.
- Dependencies: parser/sema `-verify` only under `-fopenmp` and `-fopenmp-simd`.
- Integration role: checks parser errors, valid variable-name forms, incomplete/const/threadprivate/shared restrictions, need for accessible default constructors for private copies, and conflicts with `shared`/`firstprivate`.
- Risks: some diagnostics depend on subtle distinctions such as “const-qualified variable without mutable fields cannot be private” vs “const-qualified variable cannot be private”. Changes in those rules/messages will ripple widely.
- Study notes: this is the plain-`parallel` analogue of the taskloop-simd private diagnostics file; comparing them shows where directive-specific rules diverge and where they are shared.

## `sources/llvm-project/clang/test/OpenMP/parallel_proc_bind_codegen.cpp`
- Purpose: IR test for `proc_bind(master|spread|close)` lowering on `parallel`.
- Important symbols/configuration: `main()` uses `spread` and `close`; template `tmain<T>()` uses `master`. FileCheck asserts calls to `__kmpc_push_proc_bind` with encoded mode values before `__kmpc_fork_call`.
- Dependencies: depends on the OpenMP runtime proc-bind API and Clang’s enum-to-integer mapping. `-fopenmp-simd` path asserts no runtime emission.
- Integration role: verifies that `proc_bind` is lowered as a pre-fork runtime configuration push and that different enum spellings map to distinct runtime constants.
- Risks: sensitive to runtime enum numbering; the test bakes in `spread=4`, `close=3`, `master=2`. Any ABI re-numbering or API change would require synchronized updates.
- Study notes: short file, but important for confirming that proc-bind is not represented only semantically; it has concrete runtime setup.

## `sources/llvm-project/clang/test/OpenMP/parallel_proc_bind_messages.cpp`
- Purpose: diagnostics coverage for `proc_bind(...)` on `parallel`, including OpenMP 5.1’s `primary`.
- Important symbols/configuration: versioned `expected` groups `lt50`, `ge50`, `lt51`, `ge51` distinguish accepted keywords and message text. Tests missing parentheses, duplicate clauses, invalid identifiers, and `primary` acceptance only in 5.1+.
- Dependencies: parser/sema only under `-fopenmp` and `-fopenmp-simd`.
- Integration role: pins the accepted keyword set for `proc_bind` across spec versions and ensures duplicate-clause rejection.
- Risks: almost entirely diagnostic-text-sensitive. Version matrix means a spec-policy change will require coordinated edits to multiple RUN lines and expectations.
- Study notes: pair with `parallel_proc_bind_primary_codegen.cpp`; this file establishes when `primary` is legal, while the codegen file proves how it lowers.

## `sources/llvm-project/clang/test/OpenMP/parallel_proc_bind_primary_codegen.cpp`
- Purpose: IR regression for OpenMP 5.1+ `proc_bind(primary)` lowering.
- Important symbols/configuration: both `main()` and `tmain<T>()` use `proc_bind(primary)`, and FileCheck expects `__kmpc_push_proc_bind(..., 5)` before the fork.
- Dependencies: OpenMP runtime proc-bind API plus Clang’s numeric encoding for the `primary` policy. `-fopenmp-simd` must emit no runtime calls.
- Integration role: isolates the newer `primary` mode from the older `master`/`close`/`spread` tests, making version-specific lowering easy to validate.
- Risks: like the other proc-bind codegen test, it is ABI-number-sensitive. If `primary` is ever aliased or lowered differently, this file will fail directly.
- Study notes: minimal but targeted; it exists because `primary` was added later than the other proc-bind modes and needed separate regression coverage.
