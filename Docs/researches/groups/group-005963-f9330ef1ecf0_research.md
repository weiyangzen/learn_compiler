## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_schedule_messages.cpp`
Purpose: negative parser/sema coverage for the `schedule` clause on `#pragma omp target teams distribute parallel for simd`, exercised under both `-fopenmp` and `-fopenmp-simd`.

Important symbols/configuration: `foo()` is filler; `foobool(int)` supplies non-constant/boolean expressions; `struct S1` and template parameters `T/S/N/ST` are used to provoke lookup and value-category failures inside `tmain`. The `// expected-error`, `// expected-warning`, and `// expected-note` annotations are the test oracle.

Dependencies/integration role: depends on Clang’s `-verify` diagnostic matcher and OpenMP directive parsing/semantic analysis. It checks malformed syntax, invalid schedule kinds, duplicate `schedule` clauses, chunk-expression typing, positivity checks, and template-instantiation notes in both templated and non-templated contexts.

Risks/study notes: this file is intentionally brittle to diagnostic wording. It also captures directive-specific behavior such as `runtime`/`auto` form restrictions, acceptance of valid chunk expressions, and the fact that malformed pragmas can degrade into “statement must be a for loop” errors after parse recovery.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_shared_messages.cpp`
Purpose: negative/positive semantic coverage for the `shared` clause on `target teams distribute parallel for simd`.

Important symbols/configuration: `S1` through `S5`, `a/b/c/d/f/z`, arrays `ba/ca/da`, threadprivate globals `h` and `A::x`, and reference `j` are selected to probe OpenMP data-sharing rules. `#pragma omp threadprivate(...)` annotations provide the note sites for later diagnostics.

Dependencies/integration role: exercises Clang’s OpenMP clause parser plus data-sharing classification. It checks missing parentheses, non-variable expressions, name lookup failures, valid sharing of scalars/arrays/class objects, namespace-qualified threadprivate references, and conflicts with `private`/`firstprivate`.

Risks/study notes: diagnostics here depend on subtle C++ object properties. `shared(e, g)` is accepted, while `shared(h, B::x)` is rejected because threadprivate/thread-local storage cannot be explicitly shared. The file is useful for understanding how OpenMP resolves references and namespace aliases during clause validation.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_simdlen_messages.cpp`
Purpose: despite the filename, this test targets `safelen` diagnostics on `target teams distribute parallel for simd`, across default, C++98, and C++11 modes.

Important symbols/configuration: templated `tmain<T,S,N,ST>` and plain `main` cover both dependent and non-dependent expressions. `foobool`, `S1`, and `argv[1]=2` are used to test integral-constant-expression requirements, positive-value checks, and bad type/value lookup. Preprocessor branches distinguish pre-C++11 vs C++11 diagnostic wording.

Dependencies/integration role: verifies parsing of `safelen(...)`, duplicate-clause rejection, ICE enforcement, parse recovery from malformed nested `safelen(...)`, and template-instantiation notes under `-verify`.

Risks/study notes: this test is sensitive not just to errors but to language-mode-specific wording. It is a good reference for the stricter semantics of `safelen` versus runtime-evaluated clauses like `thread_limit` or `schedule` chunk sizes.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_thread_limit_messages.cpp`
Purpose: semantic/parser coverage for `thread_limit` on `target teams distribute parallel for simd`, restricted to C++11 mode.

Important symbols/configuration: template non-type parameter `C` provides a valid compile-time value; `T` and `S1` are used for bad lookup; `argc`, `z`, and `a[1]/a[2]` exercise valid arithmetic and invalid pointer-typed expressions. Expected warnings also check parse recovery from extra `)` tokens.

Dependencies/integration role: validates OpenMP clause parsing, integral-type enforcement, positivity checking, and duplicate `thread_limit` rejection in both templated and non-templated uses. The `-fopenmp-simd` run ensures the same diagnostics exist in simd-only mode.

Risks/study notes: `thread_limit(-10u)` is intentionally accepted here, showing the test is checking “strictly positive after type rules” rather than banning syntactic negatives wholesale. This file is mainly about semantic acceptance/rejection, not codegen.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_uses_allocators_codegen.cpp`
Purpose: host IR codegen test for `uses_allocators(...)` on `target teams distribute parallel for simd`, including PCH round-tripping.

Important symbols/configuration: the file locally defines `omp_allocator_handle_t`, `omp_alloctrait_*`, and `omp_alloctrait_t` instead of including OpenMP headers. `foo()` creates `traits[10]` and `my_allocator`, then uses `uses_allocators(omp_null_allocator, omp_thread_mem_alloc, my_allocator(traits))`. `FileCheck` patterns assert mapping metadata and runtime calls.

Dependencies/integration role: verifies Clang lowers the target region through `__tgt_target_kernel`, emits host fallback to the outlined region on failure, maps `traits` as firstprivate-like data, initializes a runtime allocator with `__kmpc_init_allocator`, stores the handle, and destroys it with `__kmpc_destroy_allocator` on exit.

Risks/study notes: highly ABI- and IR-shape-sensitive. The checks are tied to a PowerPC64LE offload configuration and specific map-type constants, so this file mainly guards regressions in lowering strategy and runtime API usage.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_thread_limit_messages.cpp`
Purpose: the non-`simd` companion to the prior `thread_limit` diagnostics, targeting `#pragma omp target teams distribute parallel for`.

Important symbols/configuration: same structure as the simd variant: template `tmain<T,C>`, dummy `foo`, boolean helper, incomplete `S1`, and arithmetic/pointer expressions to force acceptance and rejection paths. Warning strings differ because the directive spelling lacks `simd`.

Dependencies/integration role: checks parser recovery, type enforcement, positivity constraints, and duplicate-clause rejection specifically for the `target teams distribute parallel for` combined directive.

Risks/study notes: most coverage mirrors the simd file, but keeping both matters because Clang diagnostics include the full directive spelling, and different directive combinations can diverge in parser tables or Sema entry points.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_uses_allocators_codegen.cpp`
Purpose: host IR codegen coverage for `uses_allocators(...)` on `target teams distribute parallel for`, without `simd`.

Important symbols/configuration: identical locally declared allocator/trait enums and struct, same `foo()` pattern with `traits[10]` and `my_allocator`, same `FileCheck` expectations for map sizes/types and runtime entry points.

Dependencies/integration role: validates that the non-simd combined directive lowers allocator setup and teardown the same way as the simd variant: target kernel launch, fallback outlined-region call, allocator construction from trait storage, and destruction at region exit.

Risks/study notes: this is effectively a directive-variant regression test. Its value is ensuring the OpenMP lowering path is consistent across closely related combined directives, not introducing allocator lifetime differences.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_private_codegen.cpp`
Purpose: extensive codegen regression coverage for `private(...)` on `target teams distribute`, including 64-bit and 32-bit targets, `-fopenmp` vs `-fopenmp-simd`, PCH reuse, and a lambda-specific path under `LAMBDA`.

Important symbols/configuration: `St` and template `S<T>` provide non-trivial constructors/copy/destructors; globals `g` and `g1` test volatile/reference handling. `tmain<T>()` privatizes a scalar, raw array, array of class objects, and a reference-backed variable. `main()` has a normal path and a lambda/nested-lambda path. `CHECK1`, `CHECK3`, and `CHECK9` split FileCheck expectations by target/mode.

Dependencies/integration role: verifies offload entry generation through `__tgt_target_kernel`, outlined team functions via `__kmpc_fork_teams`, loop scheduling via `__kmpc_for_static_init_4`/`fini`, and correct construction/destruction of privatized class objects and arrays. The `-fopenmp-simd` runs assert absence of OpenMP/offload runtime calls.

Risks/study notes: this file is very sensitive to ABI details, alignment, outlined function signatures, and ctor/dtor lowering. Key behavior to study: arrays of class types get element-wise ctor/dtor loops; `private(var)` for a reference source lowers as a new local object plus temporary pointer/reference plumbing; lambda captures are materialized explicitly in the outlined region.

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_private_messages.cpp`
Purpose: negative semantic coverage for `private(...)` on `#pragma omp target teams distribute`, with extra clause-interaction checks for `allocate(...)`.

Important symbols/configuration: local declarations of `omp_*_alloc` handles exist solely to exercise allocator-related diagnostics. `S1` through `S5`, `a/b/c/d/f`, arrays `ba/ca/da`, static member `S2::S2s`, and threadprivate `h` probe incomplete-type, constness, predetermined-sharing, constructor accessibility, and threadprivate rules.

Dependencies/integration role: checks parser failures for malformed `private(...)` and `allocate(...)`, semantic rejection of non-variables and incomplete types, const/private incompatibilities, requirement that allocators named in `allocate` also appear in `uses_allocators`, warning on thread-trait allocator use, and conflicts with `firstprivate`.

Risks/study notes: this file mixes two independent validation layers: data-sharing legality and allocator-clause cross-checking. The distinction between “const-qualified variable without mutable fields cannot be private” and “const-qualified variable cannot be private” is intentional and tied to object shape, so wording stability matters.
