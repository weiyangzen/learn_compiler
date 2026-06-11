## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_safelen_messages.cpp`
- Purpose: negative parser/semantic test for `#pragma omp master taskloop simd safelen(...)` under `-fopenmp` and `-fopenmp-simd`, across default/C++98/C++11 modes.
- Important symbols/config: `tmain<T,S,N,ST>` centralizes template-dependent cases; `foobool`, forward-declared `S1`, and `argv[1]=2` trigger non-ICE, type, and syntax failures. `expected-error/-warning/-note` annotations define exact diagnostics, including duplicate `safelen`, missing parens, nonpositive values, and non-value names.
- Dependencies/integration/risk: depends on Clang `-verify` harness and OpenMP front-end diagnostics for `master taskloop simd`. Good study case for clause parsing vs constant-expression validation vs template-instantiation notes; fragile if wording or note locations change.

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_simdlen_messages.cpp`
- Purpose: same diagnostic matrix as the prior file, but for `simdlen(...)` on `master taskloop simd`.
- Important symbols/config: identical structure around `tmain`, `foobool`, `S1`, and malformed expressions; checks duplicate `simdlen`, ICE enforcement, positivity, missing `)` recovery, and “extra tokens ignored” behavior.
- Dependencies/integration/risk: shares the same `-verify` contract with OpenMP pragma parsing. Useful for comparing `simdlen` and `safelen` handling parity; any divergence here usually indicates parser/semantic drift.

## `sources/llvm-project/clang/test/OpenMP/metadirective_ast_print.c`
- Purpose: AST-print/unparsing test for `omp metadirective`, including OpenMP 5.2 `otherwise()` spelling, older `default()`, GPU-vs-host resolution, user conditions, implementation extensions, and nested directives.
- Important symbols/config: dense `RUN:` matrix over host (`x86_64`) and GPU-like triples (`amdgcn`, `spirv64`), with and without `-fopenmp-simd`, and with `-fopenmp-version=52 -DOMP52`. `foo1` covers `otherwise`, `foo2` covers `default`; `FileCheck` asserts the printed resolved directive (`parallel`, `parallel for`, `teams distribute parallel for`, or elided `nothing`).
- Dependencies/integration/risk: depends on target triple traits, OpenMP version gates, and AST printer canonicalization. Strong integration test for metadirective selection semantics; brittle if printer formatting or default-selection policy changes.

## `sources/llvm-project/clang/test/OpenMP/metadirective_default.cpp`
- Purpose: LLVM IR codegen test proving `metadirective ... default(...)` selects either serial code, `parallel`, or `parallel for` depending on user condition truth.
- Important symbols/config: `func1`, `func2`, `func3`; `FileCheck` matches absence/presence of `__kmpc_fork_call`, outlined functions, and loop scheduling calls like `__kmpc_for_static_init_4` / `fini`.
- Dependencies/integration/risk: depends on OpenMP lowering to runtime calls rather than AST printing. Good study file for mapping directive choice to emitted IR shape; fragile around outlined function naming and loop-lowering details.

## `sources/llvm-project/clang/test/OpenMP/metadirective_device_arch_codegen.cpp`
- Purpose: target-device codegen test for `metadirective` selection by `device={arch(...)}` on AMDGPU and SPIR-V targets.
- Important symbols/config: two-stage host/device compilation via `-emit-llvm-bc` host IR and `-fopenmp-is-target-device`; `GPU` macro resolves to `"amdgcn"` or `"spirv64"` based on `__AMDGPU__`. `metadirective1` expects `teams distribute parallel for` lowering inside `target`.
- Dependencies/integration/risk: depends on offloading pipeline, target triples, and OpenMP device lowering. `FileCheck` explicitly rejects fallback `__kmpc_parallel_60` at the first outlined level, so it tightly guards arch-based directive resolution.

## `sources/llvm-project/clang/test/OpenMP/metadirective_device_isa_codegen.cpp`
- Purpose: host-side codegen test for `device={isa(...)}` context selection on `x86_64`.
- Important symbols/config: `x86_64_device_isa_selected` expects `parallel` lowering for `isa("sse2")`; `x86_64_device_isa_not_selected` expects fallback `single` lowering for unsupported ISA text.
- Dependencies/integration/risk: depends on target ISA knowledge embedded in Clang’s metadirective trait evaluation. Useful minimal test showing supported-ISA match changes runtime calls from `__kmpc_single` to `__kmpc_fork_call`.

## `sources/llvm-project/clang/test/OpenMP/metadirective_device_isa_codegen_amdgcn.cpp`
- Purpose: target-offload codegen test for AMDGPU `device={isa(...)}` selection inside `omp target`.
- Important symbols/config: guarded by `REQUIRES: amdgpu-registered-target`; `amdgcn_device_isa_selected` uses `isa("dpp")` and should emit `__kmpc_parallel_60`; `amdgcn_device_isa_not_selected` uses unsupported traits and should emit `__kmpc_single`.
- Dependencies/integration/risk: exercises host/device compilation handoff and AMDGPU feature matching. Good for studying feature-sensitive metadirective evaluation on devices; sensitive to target feature database changes.

## `sources/llvm-project/clang/test/OpenMP/metadirective_device_kind_codegen.c`
- Purpose: C codegen test for `device={kind(...)}` trait selection across host-only triples.
- Important symbols/config: `foo` contains `kind(any)`, `kind(host,cpu)`, `kind(nohost,gpu)`, and `kind(gpu)` with `default(parallel for)`. `FileCheck` verifies all host-side choices lower to `parallel` / `parallel for` runtime calls and outlined functions.
- Dependencies/integration/risk: depends on host triple classification and metadirective device-kind resolution. Useful baseline for semantic trait matching in C mode; future `kind` semantics changes will ripple here.

## `sources/llvm-project/clang/test/OpenMP/metadirective_device_kind_codegen.cpp`
- Purpose: C++ twin of the previous file, validating the same `device kind` lowering with mangled symbols and C++ front-end path.
- Important symbols/config: same pragma patterns as the C test, but checks `_Z3foov` / `_Z3barv` and C++ codegen pipeline with exceptions enabled.
- Dependencies/integration/risk: integration coverage for language-mode differences only; useful when a bug reproduces in C++ but not C.

## `sources/llvm-project/clang/test/OpenMP/metadirective_empty.cpp`
- Purpose: codegen test for metadirective branches whose selected directive is empty (`:`) or explicit `nothing`.
- Important symbols/config: both pragmas use `when(implementation={vendor(llvm)} : ...)` so the selected branch is non-parallel; `FileCheck` expects plain serial `for` loops, not OpenMP runtime calls.
- Dependencies/integration/risk: validates “valid but empty” directive semantics. Important edge case because parser success must not imply runtime lowering.

## `sources/llvm-project/clang/test/OpenMP/metadirective_implementation_codegen.c`
- Purpose: C codegen test for metadirective selection on `implementation={vendor(...)/extension(...)}`.
- Important symbols/config: `vendor(llvm)` cases resolve to `parallel`; `extension(match_all)` and `match_none` intentionally differ in whether a parallel loop runtime is emitted. `CHECK-COUNT-6` constrains the number of `__kmpc_fork_call`s.
- Dependencies/integration/risk: depends on Clang-specific implementation traits and lowering behavior. Good for distinguishing implementation-trait evaluation from device traits; brittle if extension semantics are renamed or redefined.

## `sources/llvm-project/clang/test/OpenMP/metadirective_implementation_codegen.cpp`
- Purpose: C++ analog of the previous implementation-trait codegen test.
- Important symbols/config: same trait set and loop/body structure, but checks C++ mangled functions and exception-enabled IR.
- Dependencies/integration/risk: same integration role as the C variant, ensuring implementation-trait behavior stays consistent across language modes.

## `sources/llvm-project/clang/test/OpenMP/metadirective_messages.cpp`
- Purpose: negative diagnostic test for malformed `omp metadirective` syntax and OpenMP-version-specific `default` vs `otherwise` handling.
- Important symbols/config: split by `_OPENMP >= 202111`; cases cover empty pragma, empty `when()`, malformed context sets/selectors, missing `:`, invalid directive names, unsupported ISA warnings, deprecated `default` warning in 5.2, and invalid `otherwise` usage pre-5.2. Namespace `GH139665` adds regression cases for empty metadirective and stray clause-like tokens.
- Dependencies/integration/risk: depends heavily on exact diagnostic wording and version gating. Useful primary reference for parser recovery expectations and spec transition from `default` to `otherwise`.

## `sources/llvm-project/clang/test/OpenMP/metadirective_otherwise.cpp`
- Purpose: OpenMP 5.2 codegen test for `otherwise(...)` replacing deprecated `default(...)`.
- Important symbols/config: `func4` has one false-condition branch falling back to `otherwise(parallel)` and one true-condition branch with `otherwise()` ignored; `FileCheck` proves the first emits plain `parallel`, the second emits `parallel for`.
- Dependencies/integration/risk: version-gated via `-fopenmp-version=52 -DOMP52`. Good study case for confirming `otherwise()` can mean empty fallback and not merely alias `default()`.

## `sources/llvm-project/clang/test/OpenMP/multiple_regions_per_line.cpp`
- Purpose: regression/codegen test ensuring multiple target regions originating from the same source line get unique offloading entry names and metadata ordinals.
- Important symbols/config: repeated inclusion of `multiple_regions.inc` under different `VALUE` defines, plus macro `A()` containing two `_Pragma("omp target")` blocks. `FileCheck` asserts suffixed symbols `_1`, `_2` and matching `!omp_offload.info` entries with per-line region indices.
- Dependencies/integration/risk: depends on preprocessor expansion, source-location accounting, and offload symbol mangling. High-value ABI/tooling test because duplicate names or metadata collisions break host-device linking/debugging.

## `sources/llvm-project/clang/test/OpenMP/need_device_ptr_kind_ast_print.cpp`
- Purpose: AST-print smoke test for OpenMP 6.1 `declare variant adjust_args(need_device_ptr(...))` syntax.
- Important symbols/config: `device_impl` is the variant target; `host_entry_a` uses `fb_nullify`, `host_entry_b` uses `fb_preserve`. Main simply calls both entry points; no diagnostics expected.
- Dependencies/integration/risk: depends on parser/printer support for the new `need_device_ptr` kind tokens. Minimal visible checks, so its main role is acceptance/regression rather than detailed semantic verification.

## `sources/llvm-project/clang/test/OpenMP/need_device_ptr_kind_messages.cpp`
- Purpose: diagnostic test for invalid `need_device_ptr` kind arguments in `declare variant adjust_args`.
- Important symbols/config: `host_entry_a` intentionally uses invalid `foo`, expecting both a specific invalid-kind error and a follow-on clause-parse error; `host_entry_b/c` are valid `fb_nullify` and `fb_preserve` controls.
- Dependencies/integration/risk: OpenMP 6.1-only parser coverage. Useful for validating accepted enumerants and recovery quality around clause parsing.

## `sources/llvm-project/clang/test/OpenMP/nested_loop_codegen.cpp`
- Purpose: extensive IR regression test for nested `#pragma omp loop` inside `#pragma omp parallel`, under classic CodeGen and IRBuilder paths, with/without PCH and debug info, and under `-fopenmp-simd`.
- Important symbols/config: `outline_decl` tests an outer-scope `k`; `inline_decl` tests inner declaration `int k`. `CHECK1-4` assert outlined helper structure, runtime calls (`__kmpc_fork_call`, `for_static_init/fini`, barriers), generated captured-statement helpers, and debug metadata stability.
- Dependencies/integration/risk: one of the densest integration tests here, covering parser, semantic capture, outlined-function ABI, debug info, IRBuilder parity, and PCH serialization. Fragile by design; a good study source for end-to-end OpenMP loop lowering.

## `sources/llvm-project/clang/test/OpenMP/nesting_of_regions_45.cpp`
- Purpose: version-wrapper test driving shared nesting diagnostics from `Inputs/nesting_of_regions.cpp` under OpenMP 4.5.
- Important symbols/config: `RUN:` lines vary `-Wno-openmp`, `-fno-openmp-extensions`, and verify prefixes `expected,omp45,omp45warn,omp`.
- Dependencies/integration/risk: wholly dependent on the included input file; visible role is versioned harness configuration only.

## `sources/llvm-project/clang/test/OpenMP/nesting_of_regions_50.cpp`
- Purpose: same wrapper pattern for OpenMP 5.0 nesting rules.
- Important symbols/config: runs once with `-fno-openmp-extensions` and once with `-fopenmp-extensions`, switching verify prefixes to `expected,omp50,omp`.
- Dependencies/integration/risk: integration harness for shared nesting tests; real semantics live in the included input, not shown here.

## `sources/llvm-project/clang/test/OpenMP/nesting_of_regions_51.cpp`
- Purpose: version-wrapper for OpenMP 5.1 nesting diagnostics, covering both `-fopenmp-simd` and full `-fopenmp`.
- Important symbols/config: verify prefixes `expected,omp51,omp`; second run suppresses source-uses-openmp warning.
- Dependencies/integration/risk: mostly tests driver/front-end mode combinations against shared included content.

## `sources/llvm-project/clang/test/OpenMP/nesting_of_regions_simd_45.cpp`
- Purpose: SIMD-only wrapper for nesting diagnostics under OpenMP 4.5.
- Important symbols/config: single `RUN:` with `-fopenmp-simd`, `-fno-openmp-extensions`, and verify prefixes `expected,omp45,omp45warn,omp`.
- Dependencies/integration/risk: same included-content dependency; useful for ensuring simd-only mode applies the right nesting restrictions.

## `sources/llvm-project/clang/test/OpenMP/nesting_of_regions_simd_50.cpp`
- Purpose: SIMD-only wrapper for OpenMP 5.0 nesting diagnostics.
- Important symbols/config: uses `-fopenmp-simd` and verify prefixes `expected,omp50,omp`.
- Dependencies/integration/risk: same harness role as the other nesting wrappers.

## `sources/llvm-project/clang/test/OpenMP/no_option.c`
- Purpose: sanity test showing OpenMP pragmas do not cause diagnostics when OpenMP is not enabled.
- Important symbols/config: contains `threadprivate(a, b)` and `parallel` pragmas, but `RUN:` omits `-fopenmp`; `expected-no-diagnostics`.
- Dependencies/integration/risk: parser/diagnostic behavior only. The undeclared `b` is intentionally tolerated because pragmas are ignored without OpenMP mode.

## `sources/llvm-project/clang/test/OpenMP/no_option_no_warn.c`
- Purpose: same no-OpenMP-mode tolerance test, explicitly with `-Wno-source-uses-openmp`.
- Important symbols/config: identical source body to `no_option.c`; verifies warning suppression path does not introduce other diagnostics.
- Dependencies/integration/risk: mostly driver/diagnostic-policy coverage.

## `sources/llvm-project/clang/test/OpenMP/nothing_ast_print.cpp`
- Purpose: AST-print regression for `#pragma omp nothing` used as the controlled statement of an `if`.
- Important symbols/config: `foo()` returns immediately; `main` places `#pragma omp nothing` before `foo();`. `PRINT` checks that output is the same structured `if (...) foo();` regardless of OpenMP enablement.
- Dependencies/integration/risk: depends on AST printer eliding `nothing` as semantically empty. Small but important for preserving source-like unparsing.

## `sources/llvm-project/clang/test/OpenMP/nothing_messages.cpp`
- Purpose: diagnostic/behavior test for `#pragma omp nothing`.
- Important symbols/config: shows valid standalone use, valid use under `if`, and warns on extra tokens (`seq_cst`) being ignored.
- Dependencies/integration/risk: parser recovery and warning wording are the key contract. Useful edge-case test because `nothing` must be accepted but remain syntactically strict.

## `sources/llvm-project/clang/test/OpenMP/nowait_ast_print.cpp`
- Purpose: OpenMP 6.0 AST dump/print and PCH round-trip test for the new `nowait` clause form on `target`, including optional boolean argument.
- Important symbols/config: `nowait()` function contains `target nowait`, `nowait(false)`, `nowait(true)`, and `nowait(A > 5)`. `DUMP` checks `OMPNowaitClause` plus stored expressions; `PRINT` checks normalized source output.
- Dependencies/integration/risk: covers parsing, AST storage, printing, and serialization. Good reference for clause-expression representation beyond legacy flag-style clauses.

## `sources/llvm-project/clang/test/OpenMP/num_teams_clause_ast.cpp`
- Purpose: AST-print test for `num_teams(lower:upper)` syntax across `teams`, `target teams`, and distribute variants.
- Important symbols/config: exercises literals, variables, array subscripts, nested parenthesized expressions, and templates in `test_template_type`. `CHECK` lines ensure printer preserves delimiter matching and expression text.
- Dependencies/integration/risk: parser/printer-focused, not codegen-focused. Valuable for new two-bound syntax because nested `:` parsing is delimiter-sensitive.

## `sources/llvm-project/clang/test/OpenMP/nvptx_NRVO_variable.cpp`
- Purpose: NVPTX target-side codegen regression for returning a local object by value from `declare target` code, specifically around NRVO/copy semantics.
- Important symbols/config: `struct S` with default ctor, `bar(S&)`, and `foo()` inside `declare target`. `FileCheck` expects stack allocation for return object, call to `bar`, `llvm.memcpy` from local `s` to return slot, then struct return.
- Dependencies/integration/risk: depends on offload device codegen ABI for aggregate returns. High-value binary/tooling test because miscompiled return-slot/NRVO behavior can surface only on device targets.
