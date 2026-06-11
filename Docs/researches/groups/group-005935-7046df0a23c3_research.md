## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_codegen_registration.cpp`
Purpose: end-to-end codegen regression test for `#pragma omp target parallel for simd` registration on both host and target-device compilations.

Important symbols/configuration:
- Extensive `RUN:` matrix covers `-fopenmp` vs `-fopenmp-simd`, OpenMP 4.5 vs default, PCH reuse, host IR handoff via `-fopenmp-host-ir-file-path`, and `powerpc64le`/`i386` targets.
- Test types `SA`/`SB`/`SC`/`SD`/`SE` and template `ST<x>` place target regions in methods, constructors, destructors, and a free function `bar`.
- `__attribute__((init_priority(...)))` globals (`a1`, `b1`, `b2`) drive checks for constructor registration ordering in `@llvm.global_ctors`.
- `FileCheck` patterns validate emitted offload entry names, metadata `!omp_offload.info`, target-region wrappers, and absence of runtime calls in `-fopenmp-simd` or no-target builds.

Dependencies/integration role:
- Exercises Clang front-end OpenMP lowering, host/device offload registration, ctor emission, mangling, and metadata generation.
- Depends on LLVM IR shape, OpenMP runtime entry naming, and PCH serialization stability.

Risks:
- The comment “We have 7 target regions” is stale relative to the 12 checked names/metadata entries; future edits could follow the wrong count.
- Checks are intentionally IR-structural and may be brittle against harmless IR reshaping or naming tweaks.

Study notes:
- Good anchor for understanding how target regions inside C++ special members become offload entries.
- Useful for tracing how global initialization priorities interact with offload registration.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_codegen_registration_naming.cpp`
Purpose: verifies naming of offload entry functions for `target parallel for simd`, especially with nested contexts.

Important symbols/configuration:
- `nested(int)` contains one direct target region and one inside a lambda `F` nested under `#pragma omp parallel`.
- Checks assert generated names embed the enclosing function symbol `nested` plus distinct source line numbers.
- `RUN:` coverage mirrors host/device, PCH, `-fopenmp`/`-fopenmp-simd`, and two target triples.

Dependencies/integration role:
- Covers Clang’s offload entry naming/mangling and metadata emission for nested/lambda-generated helper functions.
- Confirms device-side compilation preserves the same source-derived identifiers.

Risks:
- Line-number-based checks are sensitive to file edits.
- Lambda/helper naming is an area where AST/lowering refactors often cause churn.

Study notes:
- Minimal test if you need to study how offload names are formed from enclosing function context rather than lambda mangling alone.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_collapse_messages.cpp`
Purpose: negative parser/semantic test for the `collapse` clause on `target parallel for simd`.

Important symbols/configuration:
- Uses template `tmain<T,S,N,ST>` and `main` to trigger diagnostics in both dependent and non-dependent contexts.
- Covers syntax failures, missing parens, non-constant expressions, non-positive values, duplicate `collapse`, type-name misuse, and loop-count mismatches.
- `RUN:` matrix checks `-fopenmp` and `-fopenmp-simd` under default/C++98/C++11.

Dependencies/integration role:
- Exercises Sema validation for OpenMP clause parsing and associated-loop counting.
- Template instantiations verify diagnostic quality across dependent expressions.

Risks:
- Diagnostic text is exact-match sensitive; wording changes in Sema will break the test.
- Mixed parser + semantic coverage in one file can make failures noisier to localize.

Study notes:
- Good reference for the expected distinction between syntax errors and “expected N loops” semantic errors.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_default_messages.cpp`
Purpose: validates `default(...)` clause diagnostics for `target parallel for simd`.

Important symbols/configuration:
- Tests malformed syntax, duplicate `default`, invalid keywords, and `default(none)` data-sharing enforcement.
- Version-gated `OMP50` block checks that `default(firstprivate)` and `default(private)` are rejected before OpenMP 5.1.
- Uses nested `#pragma omp parallel default(none)` plus target directive to confirm outer data-sharing context still matters.

Dependencies/integration role:
- Exercises clause parsing plus data-sharing analysis for combined target/parallel/simd semantics.
- Depends on OpenMP version gating in Clang Sema.

Risks:
- Version-gated diagnostics can drift if OpenMP feature tables move.
- This file assumes exact wording for explicit data-sharing failures.

Study notes:
- Useful for understanding that `default(none)` enforcement still applies even on combined target constructs.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_defaultmap_messages.cpp`
Purpose: negative test for `defaultmap(...)` parsing across OpenMP 4.5, 5.0, 5.1, and 5.2.

Important symbols/configuration:
- `verify=` prefixes (`expected`, `omp45`, `omp5`, `omp51`, `omp52`, `omp5x`) encode spec-version-specific diagnostics.
- Tests missing parens, missing modifier/type separator `:`, malformed combinations, and accepted keywords changing by version (`present`, `all`).
- Template `tmain` duplicates coverage in dependent context; `main` covers non-template behavior.

Dependencies/integration role:
- Targets Clang’s versioned clause parser for `defaultmap`.
- Confirms backward-compatibility diagnostics, including OpenMP 4.5’s scalar-only behavior.

Risks:
- This is heavily spec-text-coupled; small diagnostic wording or accepted-keyword changes will ripple across many lines.
- Mixed-version expectations increase maintenance cost.

Study notes:
- Good single-file map of how `defaultmap` grammar evolved across OpenMP releases.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_depend_codegen.cpp`
Purpose: codegen regression test for `depend` lowering on `target parallel for simd`, including task creation and fallback execution.

Important symbols/configuration:
- `RUN:` matrix spans host/device, PCH, `-fopenmp` vs `-fopenmp-simd`, and 32/64-bit targets.
- `foo(int n)` uses three constructs:
  - blocking target task with `depend(in/out)` and `device(...)`
  - `nowait` target task with `if(target:a)` and VLA/pointer captures
  - `if(0)` target region lowered to host fallback task path
- `FileCheck` asserts calls to `__kmpc_omp_task_alloc`, `__kmpc_omp_target_task_alloc`, `__kmpc_omp_task_with_deps`, `__kmpc_omp_taskwait_deps_51`, and `__tgt_target_kernel`, plus host fallback helper signatures.

Dependencies/integration role:
- Connects OpenMP Sema choices to concrete LLVM IR/runtime ABI for task-depend offload.
- Verifies capture packing, dependency arrays, device-id plumbing, and fallback host execution.

Risks:
- Very ABI-sensitive: struct sizes, task payload sizes, and helper signatures differ by pointer width.
- Brittle against runtime API or IR canonicalization changes.

Study notes:
- Strong reference for how target offload with `depend` is expressed as target tasks rather than direct runtime calls.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_depend_messages.cpp`
Purpose: diagnostic coverage for `depend(...)` clause semantics on `target parallel for simd`.

Important symbols/configuration:
- Versioned expectations for OpenMP 4.5, 5.0, and 5.1 distinguish accepted dependence kinds (`depobj`, `inoutset`, iterator modifier).
- Tests syntax errors, bad dependence kinds, non-addressable expressions, invalid array sections, undeclared names, vector elements, assignments, and malformed nested sections.
- Includes an intentionally undeclared `x` use (`auto arr = x;`) to keep `arr` available as a later array-section operand.

Dependencies/integration role:
- Exercises parser and semantic checks for dependency locators and array-section validation.
- Ensures target-parallel-for-simd shares the same dependence-expression rules as other tasking constructs where applicable.

Risks:
- Dense error stacking means one parser behavior change can invalidate many following expectations.
- Array-section diagnostics are especially wording-sensitive.

Study notes:
- Useful when tracing which expressions are considered addressable lvalues for `depend`.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_device_messages.cpp`
Purpose: validates `device(...)` clause parsing and semantic restrictions.

Important symbols/configuration:
- Checks missing parens, extra tokens, type errors, duplicate `device`, undeclared names, and allowed negative special values.
- Explicitly accepts `-2` (`omp_invalid_device`) and `-1` (`omp_initial_device`) and rejects other negative integers.
- `-fopenmp-version=52` is used for both OpenMP and SIMD-only modes.

Dependencies/integration role:
- Covers clause expression typing and device-number semantic checks in Sema.
- Confirms special OpenMP runtime constants are recognized by value.

Risks:
- If the implementation changes how special device constants are modeled, these exact integer checks may need updates.

Study notes:
- Short, focused file for the accepted domain of `device(...)`.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_firstprivate_messages.cpp`
Purpose: broad negative/positive coverage for `firstprivate` on `target parallel for simd`.

Important symbols/configuration:
- Uses `#pragma omp requires dynamic_allocators` and allocator handles to test `allocate(...)` interactions and warnings.
- Class set `S1`-`S6`, threadprivate `h`, namespace alias `B::x`, and template `foomain` cover incomplete types, inaccessible copy constructors, threadprivate restrictions, arrays/statics, references, and loop-ivar conflicts.
- Includes an uninitialized-variable warning test in `xxx`.

Dependencies/integration role:
- Exercises data-sharing analysis, C++ copy-ctor accessibility, allocator diagnostics, and predetermined linear treatment of loop variables.
- Template and non-template sections ensure consistent diagnostics in dependent contexts.

Risks:
- Heavily tied to C++ special member accessibility rules and OpenMP data-sharing wording.
- Many combined-clause tests mean small ordering changes in Sema notes can break expectations.

Study notes:
- Good file for understanding when `firstprivate` implies a copy and when that copy is ill-formed.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_if_messages.cpp`
Purpose: tests `if(...)` clause parsing, directive-name modifiers, and version-specific combined-directive rules.

Important symbols/configuration:
- Covers plain `if`, malformed syntax, type-name misuse, assignments in conditions, duplicate clauses, and uninitialized-condition warning.
- OpenMP 4.5 vs 5.1 expectations differ for allowed modifiers after `target`/`parallel`; `simd` modifier becomes relevant in newer mode.
- Template `tmain` and `main` both exercise modifier combinations such as `if(target: ...)` and `if(parallel: ...)`.

Dependencies/integration role:
- Validates combined-directive modifier bookkeeping in Sema.
- Confirms only the allowed modifier set can appear on `target parallel for simd`.

Risks:
- Modifier-rule diagnostics are easy to destabilize when the combined-directive parser changes.
- This file depends on exact sequencing of “previous clause with directive name modifier specified here” notes.

Study notes:
- Helpful for understanding how many `if` clauses a combined directive can legally carry and how they must be partitioned by modifier.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_is_device_ptr_ast_print.cpp`
Purpose: AST-print regression for `is_device_ptr(...)` spelling and member/reference qualification.

Important symbols/configuration:
- `RUN:` uses `-ast-print` and PCH replay for both `-fopenmp` and `-fopenmp-simd`.
- Member function `SA::func` checks AST printer rewrites clause arguments as `this->...` for members and references.
- Template `tmain<T>` and `main` verify preserved printed form for pointers, pointer references, arrays, array refs, structs arrays, and const arrays.

Dependencies/integration role:
- Tests AST pretty-printing rather than codegen/diagnostics.
- Also implicitly validates PCH serialization of OpenMP clause AST nodes.

Risks:
- Printer formatting changes, even cosmetic, will break `FileCheck`.
- This file does not validate semantic legality beyond “expected-no-diagnostics”.

Study notes:
- Best reference here for how OpenMP clauses are reconstructed from AST in printed C++.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_is_device_ptr_messages.cpp`
Purpose: semantic diagnostics for `is_device_ptr(...)`.

Important symbols/configuration:
- Class/member and template tests cover allowed clause operands: pointers, pointer refs, arrays, array refs, arrays of structs, const arrays.
- Rejects scalars, refs-to-scalars, non-pointer objects, undeclared identifiers, and malformed syntax.
- Also checks interactions with `map`, `firstprivate`, and `private`, including “already marked as mapped” and pointer/derived-section conflicts.
- OpenMP 4.5-specific expectations are versioned via `omp4`.

Dependencies/integration role:
- Exercises clause-operand classification plus mapping conflict detection on target constructs.
- Confirms `is_device_ptr` participates in the same data-mapping bookkeeping as `map`.

Risks:
- Inter-clause conflict diagnostics are subtle and order-dependent.
- Pointer vs derived-section conflict wording can change with mapper logic refactors.

Study notes:
- Useful for distinguishing semantic acceptance of arrays in `is_device_ptr` from the more restrictive pointer-only intuition.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_lastprivate_messages.cpp`
Purpose: validates `lastprivate` parsing and C++ semantic restrictions, including OpenMP 5.1 `conditional` modifier handling.

Important symbols/configuration:
- Version split `omp45`/`omp51` changes behavior for loop variables and `conditional:` modifier.
- Types `S1`-`S6`, threadprivate vars, const objects/arrays, statics, and private assignment operators exercise copy/assignability, const restrictions, and thread-local bans.
- Allocator/`uses_allocators` interactions are also tested.

Dependencies/integration role:
- Covers lastprivate-specific assignment semantics on combined target constructs.
- Verifies predetermined linear/private behavior for loop indices across OpenMP versions.

Risks:
- Exact wording around const-qualified cases and private assignment operators is fragile.
- Mixed OpenMP-version semantics make future spec updates expensive to reflect.

Study notes:
- Good companion to `firstprivate_messages.cpp`; the key distinction here is assignment back from the last iteration.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_linear_messages.cpp`
Purpose: parser and semantic coverage for `linear(...)`, including OpenMP 5.2 modifier/step syntax.

Important symbols/configuration:
- Tests namespace-qualified names, nested-name-specifier parse pitfalls, zero step warnings, non-integral/non-pointer operands, incomplete types, threadprivate bans, and loop-local interactions.
- `OMP52` mode adds checks for `uval`, `step(...)`, and duplicate step-size modifiers.
- Template helpers `test_template`, `test_warn`, and `foomain` ensure diagnostics in dependent contexts.

Dependencies/integration role:
- Exercises both clause parsing and step semantics for the simd component of the combined directive.
- Confirms target-parallel-for-simd inherits linear restrictions used by `simd`/`for simd`.

Risks:
- Parser diagnostics around `:` vs `::` are particularly syntax-sensitive.
- The file mixes warning and error behavior; note ordering may drift.

Study notes:
- Best single file here for the difference between “legal linear variable” and “legal linear step expression.”

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_loop_messages.cpp`
Purpose: large canonical-loop-form and control-flow diagnostic suite for the associated `for` loops.

Important symbols/configuration:
- `RUN:` matrix spans OpenMP 4.5/5.0/5.1 and `-fexceptions -fcxx-exceptions`.
- Covers canonical init/condition/increment forms, integer vs floating loop vars, pointer loops, random-access iterators, step sign analysis, collapsed loops, range-for rejection, `break`/`return`/`throw` restrictions, and `order(...)` version rules.
- Defines iterator test scaffolding (`GoodIter`, `Iter0`, `Iter1`, `TC`) to force iterator-operator lookup and trip-count calculation paths.

Dependencies/integration role:
- This is a core Sema regression file for canonical loop analysis in combined target/parallel/simd constructs.
- Also touches simd-region restrictions on exceptions and nested OpenMP constructs.

Risks:
- Extremely broad coverage means failures can come from parser, Sema, iterator support, or OpenMP versioning.
- Diagnostic text and note placement are highly brittle.

Study notes:
- Strong reference if you need to understand what Clang considers a canonical OpenMP loop for both scalars and iterators.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_map_messages.cpp`
Purpose: exhaustive `map(...)` diagnostic coverage for `target parallel for simd`.

Important symbols/configuration:
- Version prefixes `lt50`, `ge50`, `lt51`, `ge51`, `omp52` reflect grammar and restriction changes across OpenMP versions.
- Tests malformed map-type syntax, invalid map kinds/modifiers, array-section bounds, incomplete types, threadprivate bans, duplicate mappings, pointer/derived-section conflicts, and disallowed `delete`/`release` on this directive.
- Template `tmain` plus `main` cover both dependent and non-dependent expressions and interactions with surrounding `target data`.

Dependencies/integration role:
- Exercises target-mapping analysis and versioned parser behavior.
- Important integration test for symbol-based mapping state that persists across nested target data regions.

Risks:
- Very sensitive to changes in map conflict detection and version-specific wording.
- A large number of similar tests can obscure which rule actually regressed.

Study notes:
- Useful reference for map-type/modifier grammar evolution and for pointer-vs-section conflict behavior before 5.0 extensions.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_messages.cpp`
Purpose: general directive-level smoke test for syntax, control-flow restrictions, and unsupported clauses.

Important symbols/configuration:
- Covers extra tokens after pragma, label/goto scope protection, `break`/`return` bans inside the OpenMP region, `default(none)` enforcement, attribute placement, and duplicate `ordered`.
- Includes an invalid top-level standalone `#pragma omp target parallel for simd` outside a loop to confirm directive placement diagnostics.
- Rejects `copyin(pvt)` as an unexpected clause.

Dependencies/integration role:
- Serves as a general Sema sanity file for the combined directive, not tied to one specific clause.
- Confirms basic structured-block and clause-allowlist rules.

Risks:
- Because it mixes many unrelated behaviors, a failure here is only a first signal and usually needs narrowing with more focused files.

Study notes:
- Good starting point before diving into clause-specific tests.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_misc_messages.c`
Purpose: C-mode parser/semantic diagnostics for the same directive family.

Important symbols/configuration:
- Uses plain C rather than C++, covering bare directives, clause syntax (`collapse`, `private`, `lastprivate`, `firstprivate`, `safelen`, `simdlen`, `nontemporal`), and loop-form checks.
- Includes branch-protected-scope diagnostics (`goto`, `return`) and nested OpenMP-in-simd rejection.
- Versioned prefixes `omp45`/`omp51` capture spec evolution for loop-variable typing and `nontemporal`.

Dependencies/integration role:
- Ensures C front-end behavior matches C++ where intended, without C++-specific type-system noise.
- Valuable for parser-only and C semantic edge cases.

Risks:
- Some diagnostics differ slightly from C++ equivalents; changes must keep language-mode distinctions intentional.
- The file is dense with parser recovery cases.

Study notes:
- Best place to study raw clause grammar behavior without templates/classes.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_nowait_messages.cpp`
Purpose: versioned diagnostics for `nowait` syntax on `target parallel for simd`.

Important symbols/configuration:
- `RUN:` matrix explicitly checks OpenMP 5.1, 5.2, and 6.0 behavior on macOS x86_64.
- Pre-6.0 expectations mostly treat parenthesized `nowait(...)` junk as extra trailing tokens; 6.0-and-later expects real clause-argument parsing errors.
- Also composes `nowait` with `device(-10u)` to ensure nearby clause parsing remains stable.

Dependencies/integration role:
- Tracks a grammar/diagnostic behavior change across OpenMP versions.
- Ensures `nowait` stays clause-compatible on the combined directive.

Risks:
- This file is specifically about evolving parser behavior; future spec-driven grammar updates may require another expectation split.

Study notes:
- Small but important for confirming how newer OpenMP treats accidental `nowait(expr)` forms.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_num_threads_messages.cpp`
Purpose: diagnostics for `num_threads(...)` on the combined directive.

Important symbols/configuration:
- Tests missing parens, duplicate clauses, non-integral expressions, undeclared/type names, negative values, and dependent template arguments.
- Template `tmain<T,S,N>` lets `N` trigger constant-value checks and instantiation notes.
- Valid positive integral forms are also included.

Dependencies/integration role:
- Covers expression typing and positivity checks for thread-count selection.
- Confirms `num_threads` remains legal on `target parallel for simd`.

Risks:
- One expectation in `main` uses a shortened error text fragment (`{{integral }}`), which is looser than most tests; that may hide small wording regressions.

Study notes:
- Straightforward file if you only need `num_threads` semantics without other clause noise.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_ordered_messages.cpp`
Purpose: validates `ordered` clause behavior specific to `target parallel for simd`.

Important symbols/configuration:
- Bare `ordered` is accepted; any parameterized `ordered(n)` is rejected on this directive.
- Tests malformed syntax, non-constant expressions, duplicate `ordered`, undeclared/type-name misuse, and wrong trailing statement.
- Template `tmain` and `main` provide both dependent and concrete cases.

Dependencies/integration role:
- Confirms directive-specific restriction that `ordered` with a parameter is not permitted here, even though other directives may accept it.
- Exercises parser recovery plus associated-loop diagnostics.

Risks:
- Diagnostic wording combines generic clause parsing with directive-specific prohibition; either side changing can affect matches.

Study notes:
- Good focused file for the distinction between “clause exists” and “that clause form is allowed on this directive.”

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_private_messages.cpp`
Purpose: parser and semantic tests for `private(...)`, including member expressions and allocator interactions.

Important symbols/configuration:
- Classes `S4`-`S7` embed pragmas inside member functions/constructors/operators to test `a`, `this->a`, base-class members, and rejection of arbitrary object-member expressions like `s.a`.
- `S6` adds `uses_allocators(omp_thread_mem_alloc)` to test allocator warnings with `private`.
- Template `foomain` and `main` cover incomplete types, inaccessible constructors, threadprivate bans, references, and statics.

Dependencies/integration role:
- Exercises data-sharing analysis plus special support for current-class members in clause parsing.
- Also checks how C++ object construction interacts with `private` copies.

Risks:
- Member-expression handling is subtle and tied to current-class context rules.
- Diagnostics for “expected variable name or data member of current class” are parser/Sema boundary sensitive.

Study notes:
- Useful when studying what class-member forms are recognized as valid list items in OpenMP clauses.

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_simd_proc_bind_messages.cpp`
Purpose: validates `proc_bind(...)` syntax and allowed enumerators.

Important symbols/configuration:
- Version split `omp50`/`omp51` tracks addition of `primary` alongside `master`, `close`, and `spread`.
- Tests missing parens, duplicate `proc_bind`, invalid tokens, and nesting with an outer `#pragma omp parallel proc_bind(close)`.
- Includes one accepted `proc_bind(master)` case.

Dependencies/integration role:
- Covers clause parsing and enum validation for the parallel component of the combined directive.
- Ensures combined directives still obey the same proc-bind allowlist as parallel constructs.

Risks:
- Versioned accepted enumerators are spec-sensitive; renaming or deprecation would require updates.

Study notes:
- Small, clean file for `proc_bind` version gating.
