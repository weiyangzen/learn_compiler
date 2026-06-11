## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_schedule_messages.cpp`

Purpose: negative/diagnostic coverage for parsing and semantic checking of `schedule(...)` on `#pragma omp teams distribute parallel for`, under both `-fopenmp` and `-fopenmp-simd`.

Important symbols/configuration:
- `// RUN:` uses `%clang_cc1 -verify` with `-Wuninitialized`; diagnostics are asserted inline with `expected-error`, `expected-warning`, and `expected-note`.
- `tmain<T, S, N, ST>` is the main template stress case. It varies loop bounds and chunk expressions through template parameters, which lets the test trigger constant-evaluation and instantiation-sensitive diagnostics.
- Helper symbols are minimal: `foo()`, `foobool(int)`, forward-declared `S1`, and locals like `k`, `argc`, `argv`.

Dependencies:
- Depends on Clang’s `-verify` testing harness and OpenMP parser/sema behavior for composite directives `target` + `teams distribute parallel for`.
- Uses C++ template instantiation to verify deferred diagnostics and note emission.

Integration role:
- Exercises malformed syntax: missing `(`, missing `)`, empty clauses, invalid schedule kind tokens, extra trailing `)`.
- Exercises semantic rules: duplicate `schedule` clauses, invalid chunk expressions, non-value names (`S`, `S1`), non-integral expressions, non-positive integer chunk sizes, and misuse of `runtime` with a chunk.
- Covers both non-template and template-instantiated paths so diagnostics are validated in immediate and dependent contexts.

Risks:
- Diagnostic text is intentionally exact; wording changes in parser/sema will break this test even if behavior is otherwise acceptable.
- Several cases rely on subtle constant-expression outcomes from template parameters like `N` and `ST`; OpenMP rule changes or evaluation-order changes could alter expected failures.
- The invalid pragma near `schedule(dynamic, schedule(...` also checks “statement must be a for loop”, so unrelated parser recovery changes may cascade.

Study notes:
- This file is a map of accepted `schedule` kinds for this directive: `static`, `dynamic`, `guided`, `auto`, `runtime`, `monotonic`, `nonmonotonic`, `simd`.
- The test distinguishes parser recovery failures from semantic failures; that separation is useful when tracing regressions in `ParseOpenMP.cpp` versus Sema OpenMP checks.
- Template instantiations `tmain<int, char, -1, -2>` and `tmain<int, char, 1, 0>` are the key cases for non-positive chunk diagnostics.

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_shared_messages.cpp`

Purpose: diagnostic coverage for the `shared(...)` clause on `#pragma omp teams distribute parallel for`, including syntax errors, invalid list items, and data-sharing conflicts.

Important symbols/configuration:
- `// RUN:` invokes `%clang_cc1 -verify` for both `-fopenmp` and `-fopenmp-simd`, with `-Wno-openmp-mapping` and `-Wuninitialized`.
- Test data types are crafted for semantic edge cases:
  - `struct S1; extern S1 a;` for incomplete-type handling.
  - `S2`, `S3`, `S4`, `S5` vary mutability, copy constructors, and accessibility.
  - `h` and `A::x` are marked `#pragma omp threadprivate`.
- `main` declares scalars, arrays, references, and class instances, then applies `shared(...)` in many combinations.

Dependencies:
- Depends on OpenMP clause parsing and data-sharing attribute analysis in Clang Sema.
- Uses threadprivate state and C++ type completeness/copyability rules to probe semantic validation.

Integration role:
- Verifies parser diagnostics for missing parentheses, empty lists, trailing commas, and non-variable expressions.
- Verifies semantic rejection of:
  - type names instead of variables,
  - incomplete types in `shared`,
  - array subscripts / ternaries instead of variable names,
  - `threadprivate` / thread-local variables,
  - conflicts with `private` and `firstprivate`.
- Also confirms ordinary variables, references, arrays, and certain class objects are accepted in `shared`.

Risks:
- The test couples OpenMP data-sharing rules with C++ object semantics; if Clang changes when it requires a complete type for `shared`, several assertions will move together.
- `threadprivate` diagnostics are asserted with exact wording and notes, so note-source changes can fail the test.
- Some accepted cases (`shared(e, g)`, `shared(j)`) serve as “no diagnostic” coverage and are easy to overlook when refactoring.

Study notes:
- This file is useful for understanding what Clang considers a valid “variable name” in clause parsing versus what later fails semantically.
- The contrast between `shared(i)` after `private(i)` / `firstprivate(i)` and standalone `shared(i)` is the clearest signal of data-sharing conflict resolution.
- Arrays `ba`, `ca`, `da` are accepted directly, which matters when comparing `shared` behavior with stricter clauses like `aligned`.

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_aligned_messages.cpp`

Purpose: parser and semantic diagnostic coverage for `aligned(...)` on `#pragma omp teams distribute parallel for simd`, including nested-name parsing, alignment expression validation, and type restrictions.

Important symbols/configuration:
- `// RUN:` compiles as C++11 with `%clang_cc1 -verify` under both `-fopenmp` and `-fopenmp-simd`.
- Early declarations are designed to trigger parsing ambiguities:
  - `struct B` with static member `ib` and `constexpr bfoo()`.
  - namespace-qualified `X::x`, global `::z`, and local pointer `B`.
- Templates drive constant-expression cases:
  - `test_template<L, T, N>` checks dependent alignment values and invalid subject types.
  - `test_warn<LEN>` checks zero/non-positive template arguments.
  - `foomain<I, C>` broadens coverage to dependent `argc`, `argv`, and reference-based alignment expressions.

Dependencies:
- Depends on Clang OpenMP parsing for `aligned(list[:alignment])`, especially interaction with C++ scope operators `::`.
- Depends on constant-expression evaluation and type classification for pointers, arrays, references, incomplete types, and ordinary scalars.

Integration role:
- Covers parser recovery for missing `(`, `)`, empty lists, bad commas, and mistaken `:` inside nested-name specifiers.
- Covers semantic rules:
  - aligned subject must be array/pointer/reference-to-array/reference-to-pointer,
  - alignment must be an integral constant expression,
  - alignment must be strictly positive,
  - non-power-of-two alignment is warned and ignored.
- Mixes template and non-template cases so both dependent and non-dependent diagnostics are exercised.

Risks:
- Several diagnostics are parser-sensitive, especially the `unexpected ':' in nested name specifier; did you mean '::'` cases.
- The file intentionally mixes variables named `B` with type `B`; parser or name-lookup changes could shift which error fires first.
- The comment `// FIXME: Should argc really be a pointer?` indicates one case documents current behavior rather than a firmly desired end state.

Study notes:
- This file is the strongest reference in this subset for the difference between clause-list parsing errors and post-lookup subject/alignment validation.
- `aligned(f:j)` is a good example of note chaining: the reference `j` is rejected because its initializer is not a constant expression.
- Accepted cases are sparse but important: plain pointer variables and pointer references are allowed; scalars, objects, and incomplete objects are not.

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_ast_print.cpp`

Purpose: AST-printer regression test for `#pragma omp teams distribute parallel for simd`, ensuring OpenMP clauses round-trip correctly across OpenMP 4.5, 5.0, and 5.1, including PCH reparse flows.

Important symbols/configuration:
- `// RUN:` matrix is the core of the test:
  - `-ast-print | FileCheck` verifies printed pragma text.
  - `-emit-pch` then `-include-pch ... -ast-print` verifies stability through serialized ASTs.
  - Separate configurations for `-fopenmp` and `-fopenmp-simd`.
  - Version feature switches use `-fopenmp-version=45`, `=50 -DOMP5`, and default/`-DOMP51`.
- `struct S`, template base `S7<T>`, derived `S8`, template function `tmain<T, N>`, and `main` provide many pragma shapes across ordinary, dependent, and inherited member contexts.
- `CHECK`, `OMP45`, `OMP50`, and `OMP51` patterns encode expected printed spellings.

Dependencies:
- Depends on Clang AST printing, FileCheck, and PCH serialization/deserialization for OpenMP directives and clauses.
- Uses version-gated OpenMP features: `if(simd:...)`, `nontemporal(...)`, and `order(reproducible:concurrent)` / `order(concurrent)`.

Integration role:
- Validates canonical printed form for many clauses: `private`, `firstprivate`, `shared`, `reduction`, `num_teams`, `thread_limit`, `allocate`, `collapse`, `simdlen`, `safelen`, `aligned`, and version-specific `if`, `nontemporal`, `order`.
- Verifies how dependent/member expressions print, especially `this->a`, `T::a`, and `S7<S>::a`.
- Confirms the printer normalizes formatting, spacing, and some qualified references while preserving pragma structure.

Risks:
- This test is brittle by design: formatting changes in AST printing, even whitespace around clause lists, will fail `FileCheck`.
- Some expected output reflects normalization rather than source fidelity, such as repeated `private(this->a)` and qualified member rendering; printer refactors can affect many checks at once.
- Version-conditioned checks must stay synchronized with OpenMP feature availability and parser/printer support.

Study notes:
- This file is about printed representation, not diagnostics; `// expected-no-diagnostics` makes that explicit.
- The PCH round-trip cases matter because OpenMP directive state must survive serialization identically enough to print the same canonical form.
- The `OMP45`/`OMP50`/`OMP51` split is the main guide to which clauses are version-gated in Clang’s printer behavior.
