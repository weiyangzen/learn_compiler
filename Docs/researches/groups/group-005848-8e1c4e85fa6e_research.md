## `sources/llvm-project/clang/test/OpenMP/declare_target_local_codegen.cpp`
- Purpose: codegen coverage for OpenMP 6.0 `declare target local`, checking host/device LLVM IR for scalars, arrays, template statics, class statics, initialized globals, and `device_type(nohost)` fallback behavior.
- Important symbols/config: `local_scalar`, `local_array`, `local_nohost_var`, `LocalStorage<T>::value`, `PlainStruct::s_member`, `local_init_var`; `read_local_storage<T>()`; `use_local_vars`, `use_nohost_local_vars`, `use_new_local_vars`; host/device `RUN:` matrix uses `-fopenmp-version=60`, AMDGPU device IR, host bitcode handoff, and PCH reuse.
- Dependencies/integration: exercises `__tgt_target_kernel` host launch path, fallback outlined host functions, and device entry initialization via `__kmpc_target_init/__kmpc_target_deinit`; verifies device locals lower as direct globals/addressspace(1) accesses rather than mapped entries.
- Risks/study notes: `device_type(nohost)` with `local` is explicitly unsupported and only warned-then-treated-as-`any`; FileCheck is tightly line-coupled and will be brittle to IR shape changes, runtime ABI field reordering, or renamed kernel-argument layout.

## `sources/llvm-project/clang/test/OpenMP/declare_target_local_map_messages.cpp`
- Purpose: semantic diagnostics for the OpenMP 6.0 rule that device-local variables must not appear in `map` clauses.
- Important symbols/config: device-local globals `x_local`, `arr_local`, `s_local`; negative coverage across `target`, `target data`, `target enter data`, `target exit data`, and multiple map-types (`tofrom`, `to`, `from`, `alloc`, `delete`).
- Dependencies/integration: pure `-verify` parser/sema test, run once with and once without a registered offload target to ensure diagnostics are frontend-driven.
- Risks/study notes: narrow scope by design; it does not test subobjects/sections of local vars, only whole variables and arrays.

## `sources/llvm-project/clang/test/OpenMP/declare_target_local_usm_codegen.cpp`
- Purpose: proves `declare target local` is unaffected by `#pragma omp requires unified_shared_memory`, unlike `enter` variables.
- Important symbols/config: `local_var` marked `local`, `enter_var` marked `enter`; `HOST/DEVICE` checks assert absence of `*_decl_tgt_ref_ptr` and offload entry for `local_var`, but presence for `enter_var`; `use_vars()` drives both inside a `target` region.
- Dependencies/integration: relies on USM mode plus host/device split compilation; compares two lowering strategies in the same file.
- Risks/study notes: negative checks (`NOT`) are the key contract here; this catches accidental reuse of enter-variable lowering for local variables.

## `sources/llvm-project/clang/test/OpenMP/declare_target_messages.cpp`
- Purpose: large sema/diagnostic matrix for `declare target` across OpenMP 4.5, 5.0/5.1, 5.2, and 6.0, including deprecated forms, clause legality, duplication/conflict rules, `device_type`, `indirect`, and new `local`.
- Important symbols/config: extensive `%clang_cc1 -verify=` matrix with version-specific prefixes; uses both host/device compilation and `-fopenmp-simd`; symbols include threadprivate vars, functions with host/nohost marking, nested `begin/end declare target`, templates, structs, locals, and cross-clause conflicts like `enter` vs `local`.
- Dependencies/integration: exercises parser, semantic state tracking, version gating via `_OPENMP`, and cross-declaration consistency rules; also checks “first use before declare target” warnings and unfinished-region EOF warnings.
- Risks/study notes: high-maintenance file because one parser wording change can affect many prefixes; good reference for exact version transitions, especially `to`→`enter` migration and new 6.0 `local` restrictions.

## `sources/llvm-project/clang/test/OpenMP/declare_target_nohost_variant_messages.cpp`
- Purpose: validates interaction between `declare target ... device_type(nohost)` and `declare variant(... match(device={kind(host)}))`.
- Important symbols/config: `fun/fun1/fun2` as nohost bases, `host_function/host_function2/not_a_host_function` as host-side variants; OpenMP 5.2 only with registered AMDGPU target.
- Dependencies/integration: sema must reject host variant binding when the selected declaration is still marked unavailable on host, but allow it when the variant itself lives in a host declare-target region.
- Risks/study notes: subtle distinction between “host match exists” and “host-callable implementation exists”; useful for availability propagation logic.

## `sources/llvm-project/clang/test/OpenMP/declare_target_only_one_side_compilation.cpp`
- Purpose: checks “only emit on one side” behavior for `declare target`/`device_type` variables when host and device triples coincide or differ.
- Important symbols/config: globals `G1..G12` in combinations of `declare variant` nohost, `begin declare target device_type(nohost/host)`, plain declare target, and follow-up `to(...) device_type(...)`; host/device `DAG` checks assert which symbols exist on which side and absence of `ref`, `llvm.used`, `omp_offload`.
- Dependencies/integration: split host/device bitcode flow across PowerPC, i386, and x86_64 triples.
- Risks/study notes: the comment notes mangling oddities/TODOs, so this file documents current behavior more than ideal behavior.

## `sources/llvm-project/clang/test/OpenMP/declare_target_variables_ast_print.cpp`
- Purpose: AST-printer regression for how declare-target status is reconstructed around variables and dependent initializers.
- Important symbols/config: a web of globals/pointers (`variable`, `variable2`, `var2`, `ptr1`, `arrptr`, `obj2`, `S1`) inside block-form and list-form `declare target`; `CHECK` expects each relevant declaration to print bracketed by its own pragma pair.
- Dependencies/integration: ensures AST serialization/printing preserves implicit declare-target propagation through referenced initializers.
- Risks/study notes: not codegen-facing; valuable for debugging AST ownership and pragma attachment, especially when a declaration becomes declare-target indirectly.

## `sources/llvm-project/clang/test/OpenMP/declare_target_visibility_codegen.cpp`
- Purpose: visibility-sensitive codegen for declare-target globals in OpenMP 4.5.
- Important symbols/config: static object `c`, static int `x`, hidden global `y`, default-visible `z`; checks only `z` gets an `.offloading.entry`, while internal/hidden symbols stay without offload entry emission.
- Dependencies/integration: host-side LLVM IR only, with offload target enabled.
- Risks/study notes: documents ABI rule that not every declare-target entity becomes an offload entry; linkage/visibility directly affect registration.

## `sources/llvm-project/clang/test/OpenMP/declare_variant.cpp`
- Purpose: small C++ sema regression around `begin/end declare variant`, especially internal-linkage warnings.
- Important symbols/config: anonymous-namespace `bar`, static `baz`, static `foo`; variant regions matched on `user={condition(1)}`, `device={kind(nohost)}`, and `device={kind(host)}`.
- Dependencies/integration: validates that variant declarations do not suppress ordinary undefined/internal-linkage warnings unexpectedly.
- Risks/study notes: the TODO notes one warning is believed wrong; this is partly a bug-tracking test.

## `sources/llvm-project/clang/test/OpenMP/declare_variant_ast_print.c`
- Purpose: AST-printer normalization test for C `declare variant` context selectors.
- Important symbols/config: many stacked pragmas on `bar(void)` using `construct`, `device`, `target_device`, `implementation/vendor`, and `extension(match_all|any|none)` selectors, including intentionally ignored unknown selectors.
- Dependencies/integration: printer canonicalizes and reorders selectors, dropping invalid pieces; run under both `-fopenmp` and `-fopenmp-simd`.
- Risks/study notes: useful to see canonical printed spelling, especially selector simplification (`target_device={kind(nohost), xxx}` prints without unknown tail).

## `sources/llvm-project/clang/test/OpenMP/declare_variant_ast_print.cpp`
- Purpose: C++ AST-printer coverage for `declare variant` on ordinary functions, templates, specializations, methods, static functions, overloaded functions, and `extern "C"` linkage.
- Important symbols/config: `foofoo<T>`, `bar`, `barbar<T,C>`, `h/h_ref`, `overload`, deduced-return cases, `SpecialFuncs`, `static_f`, `fn_linkage`; selectors include `construct`, `implementation/vendor`, `device`, and `user`.
- Dependencies/integration: stresses name printing for template-ids and member references, plus canonical output order after filtering unknown selectors.
- Risks/study notes: broad but printer-only; good study source for how Clang serializes templated variant attributes back into source-like form.

## `sources/llvm-project/clang/test/OpenMP/declare_variant_ast_x86_64.c`
- Purpose: AST-dump smoke test that `begin declare variant match(device={arch(x86_64)})` annotates enclosed declarations.
- Important symbols/config: single `bar(void)` inside the region; dump expects `FunctionDecl ... [device={arch(x86_64)}]`.
- Dependencies/integration: minimal parser/AST attribute attachment check.
- Risks/study notes: tiny but useful when arch-selector attribute plumbing changes.

## `sources/llvm-project/clang/test/OpenMP/declare_variant_bind_to_decl.cpp`
- Purpose: codegen test for `implementation={extension(match_any, bind_to_declaration)}` so variant selection binds at declaration rather than only definition.
- Important symbols/config: defines `foo()`, then redeclares `foo` inside `begin declare variant`; `main()` should call synthesized `foo$ompvariant$...` rather than base `_Z3foov`.
- Dependencies/integration: Itanium mangling, LLVM IR call-site rewriting, and generated variant thunk naming.
- Risks/study notes: narrow but ABI-relevant; any change to variant thunk generation or selection timing will trip this.

## `sources/llvm-project/clang/test/OpenMP/declare_variant_clauses_ast_print.c`
- Purpose: AST print/dump coverage for `append_args(interop(...))` on C declarations, including Windows calling-convention handling.
- Important symbols/config: `c_foov/c_foo` and Windows-only `win_foov/win_foo`; `match(construct={dispatch}, device={arch(x86_64)}) append_args(interop(targetsync))`.
- Dependencies/integration: verifies `OMPDeclareVariantAttr` stores variant callee and appended interop kinds; Windows branch ensures `_cdecl` does not disrupt printing/dumping.
- Risks/study notes: focused on clause syntax rather than selection; good reference for how appended interop args are represented in AST.

## `sources/llvm-project/clang/test/OpenMP/declare_variant_clauses_ast_print.cpp`
- Purpose: C++ AST print/dump/PCH coverage for `adjust_args` and `append_args` clauses on free functions, templates, methods, static methods, and template specializations.
- Important symbols/config: `foo_v1/v2/v3` with `adjust_args(need_device_ptr|need_device_addr|nothing)`, templated `Foo`, `bar1..bar5` with interop append-args permutations, class `A` methods, `templatebar`.
- Dependencies/integration: validates attribute attachment survives PCH and that parameter references inside clauses resolve to the correct `ParmVarDecl`s.
- Risks/study notes: especially relevant for dispatch lowering work; clause order in source is normalized in output, so this file captures canonicalization rules.

## `sources/llvm-project/clang/test/OpenMP/declare_variant_clauses_messages.cpp`
- Purpose: negative sema coverage for `declare variant` clause rules introduced in 5.1+/6.0, mainly `append_args` and `adjust_args`.
- Important symbols/config: checks missing `omp_interop_t`, incompatible variant signatures, virtual/member restrictions, varargs rejection, duplicate `adjust_args`, non-parameter references, bad `dispatch` context, duplicate `append_args`, invalid interop kinds, and C prototypes.
- Dependencies/integration: version-gated by `_OPENMP >= 202011`; covers both C and C++ and Windows C calling conventions.
- Risks/study notes: this is the main rulebook for dispatch-specific variant clauses; many diagnostics depend on type-adjusted signatures, so frontend type system changes can ripple here.

## `sources/llvm-project/clang/test/OpenMP/declare_variant_construct_codegen_1.c`
- Purpose: codegen selection for construct-based variants across `target`, `teams`, `parallel`, `for`, and `simd`, with PCH and multiple offload targets.
- Important symbols/config: four independent subtests `CK1..CK4`; key functions include `vxv/p_vxv/t_vxv`, `test_base/test_teams/test_target/test_parallel`, `t/t_for/t_simd`, and combined-selector priority between `all_vxv` and `combined_vxv`.
- Dependencies/integration: validates that outlined target/parallel regions call the correct variant, and that `-fopenmp-simd` avoids runtime calls.
- Risks/study notes: excellent study file for variant selection precedence by enclosing construct set; FileCheck is behavioral rather than exact full IR, so it documents dispatch points cleanly.

## `sources/llvm-project/clang/test/OpenMP/declare_variant_device_isa_codegen_1.c`
- Purpose: ISA-based variant selection using `match(device={isa(avx512f)})`.
- Important symbols/config: `base_saxpy` has AVX-512 variant `avx512_saxpy`; `caller` should pick base or variant depending on target feature, while `variant_caller` has `__attribute__((target("avx512f")))` and should always call the variant.
- Dependencies/integration: combines OpenMP variant matching with target-feature/multiversion style selection.
- Risks/study notes: shows selector resolution can depend on caller codegen target features, not only global compile flags.

## `sources/llvm-project/clang/test/OpenMP/declare_variant_device_kind_codegen.cpp`
- Purpose: device-kind variant codegen for `host/cpu/nohost` subsets, including priority, methods, static/internal linkage, and `extern "C"` functions.
- Important symbols/config: macros `SUBSET/CORRECT/WRONG` switch expectations under `HOST`, `CPU`, `NOHOST`; functions `bar`, `baz`, `call`, `prio_`, `prio1_`, `fn_linkage*`, `fn2`, plus methods in `SpecialFuncs` and `SpecSpecialFuncs`.
- Dependencies/integration: runs in host-only and split host/device modes across x86_64/aarch64/ppc64le; checks no alias emission and that correct variant bodies are emitted/selected.
- Risks/study notes: priority resolution between overlapping `kind(...)` sets is a central theme; this file is useful for understanding subset specificity and score-free tie breaking.

## `sources/llvm-project/clang/test/OpenMP/declare_variant_implementation_vendor_codegen.cpp`
- Purpose: vendor-based variant codegen for `match(implementation={vendor(...)})`, including score precedence.
- Important symbols/config: same structural patterns as device-kind tests: base/variant globals, methods, static funcs, priority cases `prio_` and `prio1_`, linkage tests, and multi-vendor match `fn2`.
- Dependencies/integration: host-only/PCH codegen test; checks that `llvm` vendor matches cause variant bodies to be selected and non-selected bodies are not observed in returned constants.
- Risks/study notes: score precedence is explicit here; useful when reasoning about multiple vendor selectors on the same base function.

## `sources/llvm-project/clang/test/OpenMP/declare_variant_messages.c`
- Purpose: exhaustive C parser/sema negative coverage for `declare variant`.
- Important symbols/config: malformed directive syntax, bad context sets/selectors/properties, invalid scores, non-constant score/condition expressions, construct-set syntax errors, non-function applications, multiple declarations after pragma, incompatible prototypes/calling conventions/return types, after-use/after-definition warnings, self-variant rejection, target-specific-attribute incompatibility, unknown ISA warnings, and unsupported nested-context combinations.
- Dependencies/integration: dual-version verification (`omp50` vs `omp51`) and Windows target.
- Risks/study notes: this is one of the primary diagnostic spec conformance files; many warnings intentionally recover and continue, so it also documents parser error-recovery behavior.

## `sources/llvm-project/clang/test/OpenMP/declare_variant_messages.cpp`
- Purpose: C++ counterpart to the previous file, extended for templates, overloads, storage class/inline/constexpr/exception specs, methods, constructors/destructors, deleted/defaulted functions, and deduced return types.
- Important symbols/config: templated `foofoo<T>`, `barbar<T,C>`, overloads `fn/fn1`, `SpecialFuncs`, `h<C>`, various `fn_*` declarations probing signature compatibility and declaration timing.
- Dependencies/integration: versioned diagnostics on Windows C++; heavy use of parser recovery and semantic compatibility checks between variant and base.
- Risks/study notes: especially useful for C++-specific restrictions: no constexpr, no constructors/destructors, no virtual/defaulted/deleted functions, and exact storage/inline/type matching requirements.

## `sources/llvm-project/clang/test/OpenMP/declare_variant_mixed_codegen.c`
- Purpose: mixed host/GPU kind selection for C code where one base function has host and gpu variants.
- Important symbols/config: `dev`, `hst`, `base`; `foo()` calls `base` on host, inside `target`, and directly calls concrete variants for comparison; host and NVPTX device IR are checked separately.
- Dependencies/integration: split compilation with host IR file; verifies host-side outlined fallback region still calls host variant, while device kernel calls GPU variant and omits base emission.
- Risks/study notes: concise end-to-end illustration of target-region-dependent selection across compilation sides.

## `sources/llvm-project/clang/test/OpenMP/declare_variant_mixed_codegen.cpp`
- Purpose: mixed selector codegen in C++ combining `implementation={vendor(llvm)}` and `device={kind(...)}` with scoring and linkage cases.
- Important symbols/config: same family as other variant codegen files: `bar`, `baz`, `call`, `stat_*`, method variants, `prio_`, `prio1_`, `fn_linkage*`, `fn2`, and templated `stat_unused_T`.
- Dependencies/integration: host/PCH-only IR checks via returned constants; tests overlapping selector sets, higher score wins, and unused internal variants need not be emitted.
- Risks/study notes: good reference for combined-selector matching and emission pruning; `stat_unused_no_emit` demonstrates a non-selected variant may stay unmaterialized.

## `sources/llvm-project/clang/test/OpenMP/default_firstprivate_ast_print.cpp`
- Purpose: AST print/dump coverage for `default(firstprivate)` and the implicit capture rules it induces.
- Important symbols/config: template method `SomeKernel::apply`, scalar/local cases in `foo`, aggregate/static-member cases in `bar`, and member-function nesting in `A::foo/bar`; checks printed `this->` rewriting and implicit `OMPFirstprivateClause` nodes.
- Dependencies/integration: printer/dumper plus PCH replay.
- Risks/study notes: highlights that member access under `default(firstprivate)` often materializes as captures of fields through `this`, and nested regions preserve explicit `private(z)` while still implicitly firstprivatizing others.

## `sources/llvm-project/clang/test/OpenMP/default_private_ast_print.cpp`
- Purpose: AST print/dump coverage for `default(private)` and its implicit privatization behavior.
- Important symbols/config: mirrors the previous file with `SomeKernel`, scalar `a`, struct `St`, and class `A`; checks implicit `OMPPrivateClause` formation and printing of `this->` member accesses.
- Dependencies/integration: same AST/PCH focus.
- Risks/study notes: useful contrast with `default(firstprivate)` because printer output can look similar while AST clauses differ materially (`OMPPrivateClause` vs `OMPFirstprivateClause`).

## `sources/llvm-project/clang/test/OpenMP/deferred-diags.cpp`
- Purpose: regression file for deferred diagnostics stability, not directive semantics.
- Important symbols/config: `constexpr int foo(int *x)` with self-reference initializer `int a = foo(&a);`, nested target regions in classes `A`/`B`, and incomplete-type delete warning in `TestDeleteIncompleteClassDefinition`.
- Dependencies/integration: exercises diagnostic deferral/emission around OpenMP target code and general C++ checks.
- Risks/study notes: targeted at “no crash/no infinite recursion” behavior; limited semantic assertions beyond specific warnings.

## `sources/llvm-project/clang/test/OpenMP/depend_iterator_bug.c`
- Purpose: codegen regression for `depend(iterator(...), ...)` expansion sizing in task dependencies.
- Important symbols/config: arrays `x`, `y`, `z`; functions cover single-clause multiple items, multiple clauses, multidimensional iterators, offset ranges, and 25-element cartesian expansion; checks `alloca` count and `__kmpc_omp_task_with_deps` dependency count.
- Dependencies/integration: LLVM IR emitted with optimizations disabled to keep allocation/counts visible.
- Risks/study notes: documents that iterator-expanded dependencies are flattened into a counted array of `kmp_depend_info`; useful for runtime ABI accounting bugs.

## `sources/llvm-project/clang/test/OpenMP/depobj_ast_print.cpp`
- Purpose: AST-printer coverage for `omp depobj` directives, including templated depobj operands and iterator-based depend clauses.
- Important symbols/config: typedef `omp_depend_t`, template `tmain(T argc)` with `depobj(a) depend(...)`, iterator form `iterator(i=0:*b)`, `destroy`, and `update(inout)`; `main` adds `out`, `destroy`, and `update(mutexinoutset)`.
- Dependencies/integration: AST print with and without PCH; verifies printer preserves complex array-section syntax and iterator declaration spelling.
- Risks/study notes: good compact reference for depobj surface syntax; not a lowering test, so runtime semantics are out of scope.
