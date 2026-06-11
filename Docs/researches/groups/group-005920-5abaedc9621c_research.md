## `sources/llvm-project/clang/test/OpenMP/target_data_use_device_ptr_codegen.cpp`
Purpose: end-to-end codegen regression test for `#pragma omp target data ... use_device_ptr(...)` across plain pointers, references-to-pointers, templates, globals, multiple mapped variables, conditional `if(...)`, and member/reference-like access patterns. It validates that Clang emits the correct `__tgt_target_data_begin/end` sequences and correct maptype metadata, not just parser acceptance.

Important symbols/configuration:
- `CK1` gates the active test body; `foo<T>` is the main template exercising most combinations.
- `g`, local `l`, `t`, reference params `lr`/`tr`, and `bar(float *&, int *&)` drive instantiation with `T=int`.
- `[[MTYPE00]]`..`[[MTYPE12]]` FileCheck constants encode expected OpenMP maptype bit patterns, including `RETURN_PARAM` and `ATTACH`.
- RUN lines cover 64-bit PowerPC and 32-bit i386, plus PCH replay and `-fopenmp-simd` negative checks.

Dependencies/integration:
- Depends on Clang OpenMP lowering, target offload runtime entrypoints like `__tgt_target_data_begin/end`, and LLVM IR/FileCheck stability.
- Integrates parser + semantic mapping rules with codegen details for pointer replacement inside target-data regions.

Risks:
- Extremely brittle to intentional IR shape changes, maptype bit renumbering, or runtime API naming changes.
- Some checks rely on precise temporary/store patterns, so harmless refactors can break the test.

Study notes:
- The key behavior under test is that `use_device_ptr(x)` substitutes the in-region pointer value with the device pointer without writing that device pointer back to the original host variable.
- The `if(0)`, `if(1)`, and `if(lr != 0)` cases distinguish no-offload, unconditional offload, and split control-flow lowering.
- Multi-variable forms test both repeated clauses and comma-packed `use_device_ptr(l,t)` syntax.

## `sources/llvm-project/clang/test/OpenMP/target_data_use_device_ptr_fallback_ast_print.cpp`
Purpose: AST-print regression for OpenMP 6.1 `use_device_ptr` fallback modifiers.

Important symbols/configuration:
- Tests printed forms for `fb_preserve:`, `fb_nullify:`, no modifier, and multi-variable lists.
- Uses `-fopenmp-version=61` and both direct compile and PCH replay.

Dependencies/integration:
- Exercises parser storage and AST pretty-printing, not runtime lowering.
- FileCheck assertions are against the source-like pragma text emitted by `-ast-print`.

Risks:
- Narrow scope: it proves printing fidelity, not semantic lowering or diagnostics beyond “expected-no-diagnostics”.
- Formatting changes in AST printer can require updates even if semantics are unchanged.

Study notes:
- This file is a compact reference for the exact printed syntax Clang intends to preserve for fallback modifiers.

## `sources/llvm-project/clang/test/OpenMP/target_data_use_device_ptr_fallback_codegen.cpp`
Purpose: codegen regression for OpenMP 6.1 fallback modifiers on `use_device_ptr`, specifically how they alter emitted offload maptype flags.

Important symbols/configuration:
- Preprocessor selects `FALLBACK_MODIFIER` from `FB_NULLIFY`, `FB_PRESERVE`, or empty.
- Four cases:
  - `CK1`: bare local pointer.
  - `CK2`: mapped array section plus `use_device_ptr`.
  - `CK3`: struct member pointer.
  - `CK4`: struct member with explicit map.
- `f1(void *)` is the sink used inside regions.
- FileCheck verifies `.offload_maptypes` constants such as `0x8040` vs `0x40`, and `0x8043` vs `0x43`.

Dependencies/integration:
- Ties parser/semantic fallback modifier handling to codegen bit encoding in offload descriptors.
- Depends on Clang OpenMP 6.1 support and target-offload IR emission.

Risks:
- Encoded constants are ABI-sensitive; any maptype bit definition change breaks these checks.
- The tests are intentionally minimal and do not validate dynamic runtime behavior of nullification vs preservation.

Study notes:
- The only observed semantic delta here is the extra high bit in maptypes for `fb_nullify`; default and `fb_preserve` are expected to match in emitted flags.

## `sources/llvm-project/clang/test/OpenMP/target_data_use_device_ptr_fallback_messages.cpp`
Purpose: parser/diagnostic coverage for `use_device_ptr` fallback modifiers across OpenMP 6.0 and 6.1 modes.

Important symbols/configuration:
- RUN lines compile once as OpenMP 6.0 (`omp60`) and once as 6.1 (`omp61`).
- `f1(int x, int *p, int *q)` contains only directive diagnostics.
- Cases cover:
  - 6.1-only recognition of `fb_preserve` and `fb_nullify`.
  - unknown modifier `fb_abc`.
  - malformed multiple-modifier syntax.
  - interspersed modifier/list-item misuse.
  - missing colon after modifier.

Dependencies/integration:
- Pure frontend diagnostics test; no codegen/runtime coupling.
- Uses `-verify` prefixes to distinguish version-specific expectations.

Risks:
- Diagnostic wording is intentionally asserted; parser wording churn can break the test.
- In OpenMP 6.0 mode, fallback tokens are diagnosed as undeclared identifiers rather than modifier-specific errors, which is a compatibility detail worth remembering.

Study notes:
- This file documents the current grammar boundary: exactly one recognized fallback modifier, followed by `:` and then a list.

## `sources/llvm-project/clang/test/OpenMP/target_data_use_device_ptr_if_codegen.cpp`
Purpose: regression for `target data use_device_ptr` combined with an `if(...)` clause and a nested `target is_device_ptr(...)` region.

Important symbols/configuration:
- `add_one(float *b, int dm)` is the only test function.
- `[[MYSIZE00]]` and `[[MTYPE00]]` verify offload descriptor tables for `map(tofrom:b[:1])` plus attached pointer handling.
- The outer directive is `target data ... use_device_ptr(b) if(dm == 0)`.
- Inside it, a nested `#pragma omp target is_device_ptr(b)` validates reuse of the device pointer.
- `SIMD-ONLY1` checks ensure no `__kmpc` or `__tgt` calls under `-fopenmp-simd`.

Dependencies/integration:
- Depends on Clang’s conditional offload lowering and propagation of device-pointer substitution into nested target regions.
- Validates both data environment setup and kernel launch emission.

Risks:
- This test assumes a specific lowering strategy: outer `target data` generates begin/end calls and inner target generates two `__tgt_target` calls as checked.
- Control-flow and temporary materialization checks are fragile.

Study notes:
- The interesting edge is not just `if(dm == 0)`, but that the inner `is_device_ptr(b)` must see the substituted pointer produced by the enclosing `use_device_ptr`.

## `sources/llvm-project/clang/test/OpenMP/target_data_use_device_ptr_inheritance_codegen.cpp`
Purpose: regression for `use_device_ptr` applied to an inherited base-class member (`A::ptr`) when referenced from a derived-class method.

Important symbols/configuration:
- Class hierarchy: abstract `A` with `double *ptr`, derived `B` overriding `foo()`.
- `B::foo()` contains `#pragma omp target data use_device_ptr(A::ptr)`.
- `foo()` instantiates `B` and calls `b.foo()`.
- FileCheck covers both autogenerated-style checks and explicit `CHECK1`/`CHECK2` prefixes for 64-bit and 32-bit targets.
- Expected globals: `.offload_sizes` is zero-sized element data; `.offload_maptypes` is `[0x40]` (`RETURN_PARAM` only).

Dependencies/integration:
- Exercises C++ member lookup plus OpenMP member mapping/lowering.
- Depends on constructor-emitted layout for `A`/`B`, pointer member addressing via `getelementptr`, and offload mapper runtime calls.

Risks:
- The file contains two layers of checks, so maintenance cost is higher.
- Sensitive to class layout, IR naming, and codegen cleanup choices.

Study notes:
- The key regression target is that `A::ptr` is resolved as the base subobject member and lowered as a return-only device pointer replacement, not as a full mapped pointee section.

## `sources/llvm-project/clang/test/OpenMP/target_default_ast.cpp`
Purpose: AST-print and AST-dump coverage for OpenMP 6.0 `default(...)` on `target` and `target data`, including propagation into combined/nested target constructs.

Important symbols/configuration:
- `foo()` checks `#pragma omp target default(firstprivate)` and its implicit `OMPFirstprivateClause` on `a`.
- `fun()` checks `#pragma omp target data default(firstprivate) map(a)` and implicit firstprivate capture of `x`.
- `bar()` checks `target default(firstprivate)` followed by nested `teams` and `teams distribute parallel for simd`, expecting implicit firstprivate handling of `j`, `nn`, and `i`.
- RUN lines cover `-ast-print`, `-ast-dump`, and PCH replay.

Dependencies/integration:
- Frontend-only AST coverage; no runtime/codegen checks.
- Confirms semantic construction of implicit clauses produced by `default(firstprivate)`.

Risks:
- AST dump structure is verbose and can shift with AST implementation changes.
- The test only shows cases for `firstprivate`, not the full `default` option matrix.

Study notes:
- Useful as a semantic reference for how `default(firstprivate)` on `target` becomes implicit `OMPFirstprivateClause` nodes over otherwise implicitly captured locals.

## `sources/llvm-project/clang/test/OpenMP/target_default_codegen.cpp`
Purpose: comprehensive codegen regression for OpenMP 6.0 `default(...)` behavior on `target`, covering variable categories (`scalar`, `aggregate`, `pointer`), `shared`, `firstprivate`, and a combined `target teams distribute parallel for`.

Important symbols/configuration:
- Test functions:
  - `foo1`: `default(private: scalar)` on scalar `double`.
  - `foo2`: `default(private: aggregate)` on array.
  - `foo3`: `default(private: pointer)` on pointer.
  - `foo4`: mismatched category (`pointer`) on scalar, so normal implicit behavior applies.
  - `foo5`: `default(private)` treated as “all categories”.
  - `foo6`: `default(shared)` treated as equivalent to no `default`.
  - `foo7`: `default(firstprivate)` equivalent to defaultmap-style firstprivate lowering.
  - `foo8`: combined `target teams distribute parallel for default(firstprivate)`.
- RUN lines cover 64-bit/32-bit targets, PCH replay, and `-fopenmp-simd` fallback-to-host-only lowering.
- Checks validate `__tgt_target_kernel`, offload descriptor packing, fallback host outlined functions, and OpenMP runtime calls like `__kmpc_fork_teams` and static loop init/fini.

Dependencies/integration:
- This is the main integration point between OpenMP default-clause semantics and target offload ABI generation.
- Depends on Clang OpenMP lowering, `__tgt_target_kernel` argument packing, and host fallback outlined-function generation.

Risks:
- Very brittle: thousands of IR-shape assertions across two architectures and SIMD-only mode.
- Small refactors in capture representation, defaultmap lowering, or host fallback strategy can cascade into many failures.

Study notes:
- The file doubles as a behavioral matrix:
  - private scalar lowers as by-value/private temp handling.
  - private aggregate often materializes local aggregate copies.
  - `shared` is intentionally ignored for target default semantics here.
  - `firstprivate` copies host state into outlined host/device contexts.
- The SIMD-only checks are important: they show the same source reduces to ordinary host code with no offload runtime calls.

## `sources/llvm-project/clang/test/OpenMP/target_default_messages.cpp`
Purpose: negative diagnostic coverage for `default` on `target` across OpenMP 6.0 and 5.2.

Important symbols/configuration:
- RUN lines test both `-fopenmp` and `-fopenmp-simd` in 6.0 mode, plus 5.2 mode.
- In `OMP60`:
  - malformed syntax (`default`, `default(`, `default()`, missing `)`).
  - invalid argument `default(x)`.
  - semantic enforcement of `default(none)` requiring explicit mapping/data-sharing for `x`.
- In `OMP52`:
  - `default(firstprivate)` and `default(private)` on `target` are rejected as unexpected clauses.
  - `default(shared)` on `target teams distribute simd` is also rejected.

Dependencies/integration:
- Frontend parser + semantic diagnostics only.
- Uses `-verify` and `-Wuninitialized`, though the core assertions are OpenMP errors/notes.

Risks:
- Diagnostic strings are tightly matched.
- Version-gated behavior is easy to regress if clause availability tables change.

Study notes:
- This file captures the language-version transition: `default` on `target` is an OpenMP 6.0 feature, not valid in 5.2, and `default(none)` is enforced through explicit-mapping requirements rather than a softer warning.
