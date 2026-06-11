## `sources/llvm-project/clang/test/OpenMP/taskloop_loop_messages.cpp`
- Purpose/config: exhaustive C++ semantic test for `#pragma omp taskloop` loop-canonicalization and control-flow diagnostics; `RUN` lines compare `-fopenmp` vs `-fopenmp-simd` and OpenMP 4.5 vs 5.x (`omp4`/`omp5` expected tags).
- Important symbols/dependencies: `test_iteration_spaces`, iterator mocks (`Iter0`, `Iter1`, `GoodIter`), templates `TC`/`dotest_gt`, `threadprivate(sii)`, `globalii`, `reg0`; depends on Clang verifier comments and OpenMP loop-form rules for integers, pointers, and random-access iterators.
- Integration/risk/study notes: guards parser/Sema behavior for init/cond/incr forms, collapse, data-sharing conflicts, exceptions, `break`/`return`, and version-specific `!=` acceptance; high-value study areas are iterator-difference requirements and how loop-step sign is inferred from the condition.

## `sources/llvm-project/clang/test/OpenMP/taskloop_misc_messages.c`
- Purpose/config: C diagnostic coverage for baseline `taskloop` misuse, using `-verify` under both OpenMP and OpenMP-SIMD frontends.
- Important symbols/dependencies: functions exercise bare directives, non-loop followers, protected-scope branching with labels, duplicate `nogroup`, malformed clause tokenization, and `collapse`/`private`/`lastprivate`/`firstprivate` parse errors.
- Integration/risk/study notes: this is mostly parser/Sema regression protection for directive grammar and region-scope restrictions (`goto`, `return`); useful for studying how Clang surfaces clause syntax recovery while still validating subsequent loop-shape errors.

## `sources/llvm-project/clang/test/OpenMP/taskloop_num_tasks_messages.cpp`
- Purpose/config: negative tests for `num_tasks(...)` on `taskloop`, built in normal and simd-only modes with high error limit.
- Important symbols/dependencies: `tmain` and `main` duplicate the same cases across template and non-template contexts; checks malformed parentheses, duplicate clauses, non-value names (`S`, `S1`), non-positive values, and `grainsize`/`num_tasks` mutual exclusion.
- Integration/risk/study notes: protects clause-expression parsing and semantic validation of strictly positive integer arguments; template instantiations ensure diagnostics remain stable with dependent expressions.

## `sources/llvm-project/clang/test/OpenMP/taskloop_priority_messages.cpp`
- Purpose/config: negative coverage for `priority(...)` clause parsing/validation on `taskloop`.
- Important symbols/dependencies: same test pattern as `num_tasks`; validates syntax recovery, duplicate `priority`, misuse of type names, and non-negative integer requirement (`0` accepted, `-1` rejected).
- Integration/risk/study notes: ensures `priority` semantics differ from `num_tasks`/`grainsize` in allowing zero; good study comparison for clause-specific integer constraints implemented by Sema.

## `sources/llvm-project/clang/test/OpenMP/taskloop_private_codegen.cpp`
- Purpose/config: LLVM IR codegen regression for `taskloop private(...)`, including PCH, lambda, blocks, and VLA-array variants; `fopenmp-simd` runs assert no runtime task calls.
- Important symbols/dependencies: template `S<T>`, `tmain<T>`, global `g`, many `FileCheck` type/layout assertions around `__kmpc_omp_task_alloc`, `__kmpc_taskloop`, private storage structs, mapping helpers, duplication callbacks, and destructors.
- Integration/risk/study notes: verifies ABI-relevant layout of task/private payloads and lifetime handling for scalars, arrays, class types, and captures; main risk surface is silent drift in task struct layout, destructor registration, or duplicate-private initialization.

## `sources/llvm-project/clang/test/OpenMP/taskloop_private_messages.cpp`
- Purpose/config: semantic validation for `private(...)` on `taskloop`, including allocator syntax and member-expression cases.
- Important symbols/dependencies: classes `S4`-`S7` encode private constructors, member access, inheritance, and template instantiation; also tests incomplete types, `threadprivate` vars (`h`, `B::x`), references, static locals, and `allocate(omp_thread_mem_alloc: ...)` warnings.
- Integration/risk/study notes: protects data-sharing rules and object construction requirements for private copies; useful study points are what counts as a legal “variable name or data member of current class” and when thread-trait allocators are only warned, not rejected.

## `sources/llvm-project/clang/test/OpenMP/taskloop_reduction_codegen.cpp`
- Purpose/config: IR regression for `taskloop reduction(...)` with scalar, array-section, reference, VLA, and user-declared reduction cases on PPC64LE; simd-only mode again must not emit OpenMP runtime calls.
- Important symbols/dependencies: `struct S`, `#pragma omp declare reduction`, threadprivate global `a`, VLA `e[argc+100]`, and dense `FileCheck` coverage for `kmp_taskred_input_t`, `__kmpc_taskgroup`, `__kmpc_taskred_init`, reduction init/combine/fini helpers, TLS `reduction_size*`, and debug-info symbols.
- Integration/risk/study notes: this is ABI-sensitive runtime integration coverage for task reductions, especially array-section sizing and helper emission; study the four reduction entries to see how Clang lowers plain scalars versus class arrays and VLAs.

## `sources/llvm-project/clang/test/OpenMP/taskloop_reduction_messages.cpp`
- Purpose/config: large semantic matrix for `reduction(...)` on `taskloop` across OpenMP 4.5, 5.1, 5.2, and 6.0, plus C++98/C++11 and simd-only modes.
- Important symbols/dependencies: exercises reduction identifier parsing, built-in operators, version-specific `-` deprecation, declare-reduction lookup, incomplete/const/threadprivate/static-member items, references not naming the same storage in all threads, `nogroup` incompatibility, and `task` modifier rejection.
- Integration/risk/study notes: protects both grammar and subtle sharing/reduction rules; highest study value is the version drift in accepted identifiers and how taskloop forbids several otherwise-familiar reduction patterns from parallel/worksharing contexts.

## `sources/llvm-project/clang/test/OpenMP/taskloop_reduction_messages_attr.cpp`
- Purpose/config: attribute-syntax mirror of the prior reduction diagnostics using `[[omp::directive(... )]]` and `[[omp::sequence(... )]]`.
- Important symbols/dependencies: reuses nearly the same class/value setup and error expectations, but validates OpenMP attribute parsing instead of pragma parsing, including threadprivate attributes and combined-sequence forms.
- Integration/risk/study notes: ensures attribute spelling reaches the same Sema paths and emits equivalent diagnostics; good study file for confirming pragma/attribute parity and for spotting any gaps specific to `omp::sequence`.

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_aligned_messages.cpp`
- Purpose/config: semantic tests for `taskloop simd aligned(...)`, especially colon parsing, name lookup, type restrictions, and alignment-value validation.
- Important symbols/dependencies: `B`, `X::x`, global pointer `z`, templates `test_template`/`test_warn`, plus mixed integer/pointer/reference cases and power-of-two warnings.
- Integration/risk/study notes: covers a tricky parser corner where `:` can mean clause separator or nested-name typo; study the distinction between legal aligned subjects (arrays/pointers/references) and the constant-expression rules for the optional alignment.

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_ast_print.cpp`
- Purpose/config: AST-print canonicalization test for `taskloop simd` clauses under OpenMP 5.0 vs 5.1, including PCH reuse.
- Important symbols/dependencies: template `tmain<T,N>` and `main` contain rich clause combinations: `task_reduction`, `allocate`, `if(taskloop:...)`, `if(simd:...)`, `priority`, `safelen`, `linear`, `aligned`, `grainsize`/`num_tasks`, `nontemporal`, and `order(concurrent)` vs `order(reproducible: concurrent)`.
- Integration/risk/study notes: guards pretty-printer round-tripping and version-specific syntax rendering, not runtime behavior; especially useful for understanding which clauses belong to taskloop, simd, or both in combined form.

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_codegen.cpp`
- Purpose/config: LLVM IR lowering test for `taskloop simd` across OpenMP 4.5 and newer; simd-only mode must avoid OpenMP runtime emission.
- Important symbols/dependencies: checks `__kmpc_taskgroup`, `__kmpc_omp_task_alloc`, `__kmpc_taskloop`, task payload bounds/step fields, `priority`, `nogroup`, `grainsize`, `num_tasks`, `collapse`, `simdlen`, `safelen`, and emitted vectorization metadata on task bodies.
- Integration/risk/study notes: important combined-construct bridge between task scheduling and loop-vectorization metadata; main study target is how taskloop bounds are materialized in runtime structs while loop metadata remains attached to the outlined task function.

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_collapse_messages.cpp`
- Purpose/config: syntax/semantic diagnostics for `collapse(...)` on the combined `taskloop simd` directive.
- Important symbols/dependencies: template `tmain<T,S,N,ST>` and `main` cover missing parentheses, non-ICE arguments, dependent values, duplicates, non-positive values, and mismatch between requested collapse depth and actual number of following `for` loops.
- Integration/risk/study notes: validates both constant-expression rules and structural loop counting; study how Clang emits “as specified in 'collapse' clause” notes to connect clause parsing with later loop-nest validation.

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_final_messages.cpp`
- Purpose/config: negative tests for `final(...)` on `taskloop simd`.
- Important symbols/dependencies: template/non-template duplication checks malformed syntax, duplicate `final`, non-value names, assignment expressions, and arbitrary scalar/conditional expressions that are otherwise acceptable final conditions.
- Integration/risk/study notes: narrow file, mainly parser/Sema coverage for clause grammar; useful as a minimal contrast with `priority`/`grainsize` because `final` accepts general expressions rather than constrained integer values.

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_firstprivate_codegen.cpp`
- Purpose/config: IR regression for `taskloop simd firstprivate(...)`, with normal, PCH, lambda, blocks, and VLA-array variants; simd-only again asserts no runtime calls.
- Important symbols/dependencies: template `S<T>` with copy constructor, globals `g`/`sivar`, and extensive `FileCheck` assertions for capture structs, copying original values into private storage, class-array copy construction, scalar/array memcpy, duplicate callbacks, and destructor helpers.
- Integration/risk/study notes: complements `private_codegen` by verifying copy-in semantics instead of default-init semantics; key study area is how Clang stores original captured addresses in task shareds so duplicate tasks can reconstruct firstprivate state correctly.

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_firstprivate_messages.cpp`
- Purpose/config: semantic diagnostics for `firstprivate(...)` on `taskloop simd`, including construction, reference, allocator, and loop-variable conflicts.
- Important symbols/dependencies: classes `S1`-`S6`, `threadprivate(h)`, templated `foomain`, and mainline tests for incomplete types, inaccessible copy ctors, const objects/arrays, static members, `private`/`lastprivate`/reduction interactions, and loop iteration variables predetermined as `linear`.
- Integration/risk/study notes: high-value file for understanding combined-construct data-sharing rules; especially important are copy-constructor availability, threadprivate bans, and the extra prohibition against firstprivatizing the loop induction variable.

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_grainsize_messages.cpp`
- Purpose/config: clause-diagnostic coverage for `grainsize(...)` on `taskloop simd`, under default and OpenMP 5.1 configurations.
- Important symbols/dependencies: template/non-template duplication checks syntax recovery, duplicate clauses, type-name misuse, non-positive integers, and mutual exclusion with `num_tasks`.
- Integration/risk/study notes: mostly the simd-combined analogue of `taskloop_num_tasks_messages.cpp`; study it alongside `num_tasks` to see the identical parsing scaffolding but different semantic constraint and exclusivity rule.
