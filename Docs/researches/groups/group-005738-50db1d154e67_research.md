## `sources/llvm-project/clang/test/CodeGen/address-safety-attr.cpp`
Purpose: regression test for when Clang attaches `sanitize_address` IR attributes under `-fsanitize=address`, including interaction with declaration-vs-definition placement, templates, macros, globals, and ignorelists. Important symbols/config: `NoAddressSafety*`, `AddressSafetyOk`, `IgnorelistedFunction`, `Template*`, generated `__cxx_global_var_init*`, and FileCheck prefixes `WITHOUT/ASAN/BLFUNC/BLFILE`; integration is with ASan codegen attribute plumbing and ignorelist matching by function/file. Risks/study notes: easy place for regressions in attribute propagation across included files, macro expansions, template instantiations, and synthesized C++ global init/dtor helpers.

## `sources/llvm-project/clang/test/CodeGen/address-sanitizer-and-array-cookie.cpp`
Purpose: checks ASan handling of C++ array cookies for `new[]`/`delete[]`, including `nothrow`, placement new, and a flag that forces poisoning for all array new overloads. Important symbols/config: `CallNew`, `CallNewNoThrow`, `CallDelete`, `CallPlacementNew`, `CallNewWithArgs`, `__asan_poison_cxx_array_cookie`, `__asan_load_cxx_array_cookie`, and `-fsanitize-address-poison-custom-array-cookie`; integration role is validating frontend selection of ASan runtime hooks around array allocation/deallocation. Risks/study notes: overload classification is subtle, and placement/custom-arg new must not be over-instrumented unless the explicit poison-all flag is enabled.

## `sources/llvm-project/clang/test/CodeGen/address-space-cast.c`
Purpose: minimal smoke test that an address-space-qualified pointer global initialized from an integer constant parses and lowers without crashing. Important symbols/config: `serial_ctrl` in `address_space(1)` and `-Wno-int-conversion`; integration is basic address-space constant emission in LLVM IR. Risks/study notes: tiny test, but useful for catching regressions in constant initialization and pointer typing across non-default address spaces.

## `sources/llvm-project/clang/test/CodeGen/address-space-compound-literal.c`
Purpose: verifies that compound literals of an address-space-qualified typedef become globals in the correct address space. Important symbols/config: typedef `a __attribute__((address_space(1)))`, global `x = &(a){1}`, and a grep for `internal addrspace(1) global i32 1`; integration is C compound-literal lowering plus address-space-aware storage placement. Risks/study notes: typedef-carried address spaces are easy to drop during desugaring.

## `sources/llvm-project/clang/test/CodeGen/address-space-field1.c`
Purpose: ensures struct field access preserves pointee address spaces through loads, GEPs, and stores. Important symbols/config: macros `__addr1/__addr2`, struct `S`, function `test_addrspace`, and detailed FileCheck of `ptr addrspace(1|2)` IR; integration is CodeGen for member access on qualified pointers. Risks/study notes: member access often canonicalizes through default pointers, so this guards against silent address-space loss in GEP formation.

## `sources/llvm-project/clang/test/CodeGen/address-space-ptr32.c`
Purpose: tests MSVC `__ptr32` support on x86_64 Windows, including object size, IR type mapping to `addrspace(270)`, and implicit casts when calling normal 64-bit pointer APIs. Important symbols/config: `foo/bar/baz/fugu`, `test_calling_strlen_with_32_bit_pointer`, `addrspacecast`, and static assertion that normal pointers are still 8 bytes; integration is Microsoft ABI compatibility for 32-bit qualified pointers. Risks/study notes: mixing `__ptr32` with unqualified function signatures must insert the cast exactly once and preserve `sizeof` semantics.

## `sources/llvm-project/clang/test/CodeGen/address-space.c`
Purpose: broad address-space regression suite across globals, arrays, indirect loads/stores, memcpy for aggregates, void-pointer arithmetic, and target-specific global address-space lowering on x86 vs AMDGCN. Important symbols/config: globals `foo/ban/a/A/B`, `test1`-`test5`, target-dependent FileCheck prefixes `X86/AMDGCN`, and `llvm.memcpy.p0.p2`/`p2.p0`; integration role is end-to-end IR typing for non-default address spaces. Risks/study notes: AMDGCN-specific addrspacecasts and static-const placement are particularly sensitive to target datalayout changes.

## `sources/llvm-project/clang/test/CodeGen/addrsig.c`
Purpose: validates `.addrsig` assembly emission under `-faddrsig` and that only address-significant referenced globals are listed. Important symbols/config: extern arrays `g1/g2`, functions `f1/f2`, and assembly checks for `.addrsig_sym g1` but not `g2`; integration is codegen-to-assembly support for linker address-significance tables. Risks/study notes: reference kinds matter here: returning a symbol address must mark it significant, while value-only data access should not.

## `sources/llvm-project/clang/test/CodeGen/afn-flag-test.c`
Purpose: checks that `-fapprox-func` adds the LLVM `afn` fast-math call flag to libm-style calls. Important symbols/config: `afn_option_test`, external `exp`, and `CHECK-AFN` vs `CHECK-NO-AFN`; integration is frontend mapping from language flag to call-site FP attributes. Risks/study notes: this is a narrow call-site property, so optimizer or callee attributes should not be confused with the intended per-call emission.

## `sources/llvm-project/clang/test/CodeGen/aggregate-assign-call.c`
Purpose: regression test for lifetime marker placement around sret temporaries created during aggregate assignment from function returns, including control-flow with `break`. Important symbols/config: `struct S`, `foo`, `foo_int`, `bar`, `baz`, `__attribute__((optnone))`, `llvm.lifetime.start/end`, and `llvm.memcpy`; integration is stack-temp management in aggregate CodeGen at `-O1` vs `-O0`. Risks/study notes: lifetime.end must dominate all exits from the temporary’s live range; the statement-expression plus `break` case is specifically guarding awkward CFG paths.

## `sources/llvm-project/clang/test/CodeGen/aix-builtin-cpu-is.c`
Purpose: verifies lowering of `__builtin_cpu_is` on AIX PowerPC for many processor-name spellings, including cases that constant-fold to `0` and cases that read `_system_configuration`. Important symbols/config: multiple `RUN`-generated single-file mains, `_system_configuration` field load at byte offset 4, and value checks for `power7/power8/...`; integration is AIX-specific builtin expansion and alias-name recognition. Risks/study notes: CPU-name tables and exact system-configuration offsets are ABI-sensitive and easy to regress when updating target metadata.

## `sources/llvm-project/clang/test/CodeGen/aix-builtin-cpu-supports.c`
Purpose: large matrix test for AIX `__builtin_cpu_supports`, covering constant true/false features, `_system_configuration` bit/field probes, and `getsystemcfg` syscall-based checks. Important symbols/config: `CHECKOP/OPRT/OPMASK/SYSCONF/SYSCALL`, feature names like `altivec`, `htm`, `mma`, `arch_*`, and the declared `_system_configuration` layout; integration is frontend feature-name mapping to AIX runtime capability sources. Risks/study notes: there are multiple lowering strategies in one file, so layout offsets, masks, and comparison operators all matter and can drift independently.

## `sources/llvm-project/clang/test/CodeGen/aix-builtin-mapping.c`
Purpose: ensures AIX `-mlong-double-64` mode maps certain `long double` builtins to 64-bit `double` LLVM intrinsics rather than IBM128 library semantics. Important symbols/config: `__builtin_modfl`, `__builtin_frexpl`, `__builtin_ldexpl`, and checks for `llvm.modf.f64`, `llvm.frexp.f64.i32`, `llvm.ldexp.f64.i32`; integration is builtin lowering conditioned on target long-double mode. Risks/study notes: the ABI mode switch is the key: wrong mapping would silently call the wrong precision/runtime family.

## `sources/llvm-project/clang/test/CodeGen/aix-common.c`
Purpose: diagnostics test that variable aliases into `-fcommon` storage are rejected on AIX. Important symbols/config: common global `xxxxxx`, alias declaration `yyyyyy`, `-verify`, and `gggggg` returning `&yyyyyy`; integration is semantic validation of alias legality under AIX/common-section rules. Risks/study notes: this is frontend semantic policy, not IR shape, so codegen changes should not mask the expected error.

## `sources/llvm-project/clang/test/CodeGen/alias.c`
Purpose: comprehensive alias codegen test for variables/functions/TLS/weak aliases, calling conventions, visibility/linkage inheritance, and asm output. Important symbols/config: `g0/g1`, `TL_WITH_ALIAS/__libc_errno`, `f0/f1`, `foo1/foo`, `inner/inner_a`, `test8_*`, `test10_foo`, `test12_alias`, `test13_alias`, plus prefixes `CHECKBASIC/CHECKCC/CHECKASM/CHECKGLOBALS`; integration role is GNU alias lowering to LLVM aliases and symbol emission. Risks/study notes: aliases must preserve aliasee emission, TLS-ness, linkage, CC, and avoid emitting misleading `.size` directives for assembly aliases.

## `sources/llvm-project/clang/test/CodeGen/alias.cpp`
Purpose: C++ alias test focused on mangling requirements in `alias` attributes plus a positive namespace/`asm` name case. Important symbols/config: error cases under `ERR`, fix-it suggestions to mangled names, `operator new` alias rejection, and `libc::log2` aliasing via `__asm__("log2")`; integration is semantic validation of alias targets in mangled C++ namespaces. Risks/study notes: the test is mainly about diagnostics quality and fix-its, so mangling changes or alias target lookup changes will surface here quickly.

## `sources/llvm-project/clang/test/CodeGen/align-global-large.c`
Purpose: regression test for very large `aligned(...)` attributes on globals and locals. Important symbols/config: `x`, local `y`, alignment `0x100000`, and simple textual checks for `align 1048576`; integration is attribute parsing plus large-alignment IR emission on i686. Risks/study notes: this file exists because of a past crash; large numeric alignment handling is the main fragility.

## `sources/llvm-project/clang/test/CodeGen/align-local.c`
Purpose: verifies stack allocations honor type and variable alignment attributes. Important symbols/config: aligned typedef `ff` and local anonymous struct `b __attribute((aligned(16)))`; integration is local alloca alignment in LLVM IR. Risks/study notes: both typedef-carried and declaration-carried alignment must survive lowering.

## `sources/llvm-project/clang/test/CodeGen/align-loops.c`
Purpose: checks that `-falign-loops` becomes target loop-alignment directives in assembly. Important symbols/config: `foo`, `bar`, x86-only requirement, and `.p2align 3` vs `.p2align 5` for 8 vs 32 byte alignment; integration is frontend/CodeGen plumbing into `llvm::TargetOptions` and asm emission. Risks/study notes: assembly-level checks are brittle to codegen structure, but necessary because the behavior is not visible in LLVM IR.

## `sources/llvm-project/clang/test/CodeGen/align-param.c`
Purpose: ensures parameter allocas get ABI-preferred alignment and explicit aligned attributes are honored. Important symbols/config: `test(long long x)` expecting `alloca i64, align 8`, and `test2(struct X x __attribute((aligned(16))))`; integration is prologue stack-slot creation for formal parameters. Risks/study notes: parameter spill slots are easy to under-align on 32-bit targets.

## `sources/llvm-project/clang/test/CodeGen/align-wasm.c`
Purpose: verifies Wasm stack/local alignment for a local `float[4]`. Important symbols/config: `test1_g`, external sink `test1_f`, and expected `alloca [4 x float], align 16` on wasm32 and wasm64; integration is target-specific preferred stack alignment for vector-like arrays. Risks/study notes: Wasm datalayout or stack model changes could silently alter local alignment.

## `sources/llvm-project/clang/test/CodeGen/align-x68_64.c`
Purpose: checks x86_64 target-dependent “large array” alignment behavior for globals and locals, especially Windows MSVC differences. Important symbols/config: global `arr[16]`, local `float x[4]`, and separate `CHECK` vs `MSVC` expectations (`align 16` vs `align 8/4`); integration is target ABI-dependent preferred alignment selection. Risks/study notes: this guards against accidentally applying SysV-style large-array alignment rules to MSVC.

## `sources/llvm-project/clang/test/CodeGen/align_value.cpp`
Purpose: validates `align_value` on pointer-like types and parameters by checking inserted `llvm.assume("align")` metadata rather than changing the raw pointer type. Important symbols/config: typedef `aligned_double`, struct `ad_struct`, accessors `foo/goo/bar/car/dar/ret`, and negative cases `no1`-`no4`; integration is alignment assumption propagation from declarations, fields, refs, and returns. Risks/study notes: the distinction between “pointer is aligned” and “pointer object itself” is central; only dereferenced/loaded values should gain assumptions.

## `sources/llvm-project/clang/test/CodeGen/aligned-sret.c`
Purpose: ensures sret parameters carry explicit alignment when returning an aligned aggregate type. Important symbols/config: `simd_double4`, `simd_double4x4`, `matrix_double4x4`, and `ident` expecting `sret(... ) align 16`; integration is ABI lowering for aligned aggregate returns. Risks/study notes: missing sret alignment can miscompile vector/matrix returns on targets relying on stack/result-slot alignment.

## `sources/llvm-project/clang/test/CodeGen/aligned_alloc-libcall.c`
Purpose: verifies `-fno-builtin-aligned_alloc` attaches the corresponding `nobuiltin` function attribute at the call site. Important symbols/config: declaration `aligned_alloc`, function `test`, and expected call attribute set containing `"no-builtin-aligned_alloc"`; integration is frontend suppression of builtin knowledge for a specific library call. Risks/study notes: this matters when the compiler would otherwise infer stronger semantics or fold special alignment behavior.

## `sources/llvm-project/clang/test/CodeGen/alignment.c`
Purpose: mixed alignment regression suite for globals, reduced alignment via typedefs, vector/ext_vector types, casts, and huge stack allocations across ELF vs COFF. Important symbols/config: globals `a/b/test5`, typedefs `myint`, `packedfloat4/3`, `float4align64/16/2`, `BigVecTy`, and functions `test1`-`test7`; integration is attribute propagation into load/store/alloca alignment and target caps on huge alignment (`16384` vs `8192`). Risks/study notes: reduced typedef alignment and no-op casts are classic places to accidentally recover natural alignment.

## `sources/llvm-project/clang/test/CodeGen/alignof.c`
Purpose: sanity test that `__alignof__` on a bitfield-containing struct instance is computed correctly. Important symbols/config: `enum e0`, struct `s0`, global `t1_tmp`, and `f0` expecting `ret i32 4`; integration is layout/alignment calculation for bitfield aggregates. Risks/study notes: tiny file, but it catches accidental ABI/layout shifts around enums inside bitfields.

## `sources/llvm-project/clang/test/CodeGen/alloc-align-attr.c`
Purpose: tests `alloc_align` attribute lowering to post-call `llvm.assume("align")`, especially parameter-index mapping after IR lowering/casting of source-language arguments. Important symbols/config: allocators `m1`-`m4`, `test1`-`test6`, empty and multi-field structs, and widening/truncation/sext/trunc-to-i64 logic; integration is semantic-to-IR mapping for alignment-providing allocation APIs. Risks/study notes: the hard part is matching source parameter numbering to actual IR arguments when aggregates are elided or expanded.

## `sources/llvm-project/clang/test/CodeGen/alloc-fns-alignment.c`
Purpose: checks which standard allocation calls get return alignment information today: no special align attrs for `malloc/calloc/realloc`, dynamic `llvm.assume` for variable-align APIs, and direct `align N` on constant-alignment calls. Important symbols/config: wrappers around `malloc/calloc/realloc/aligned_alloc/memalign`; integration is builtin allocation modeling in Clang codegen after D118804 semantics. Risks/study notes: behavior intentionally differs by API and constant-vs-variable alignment, so simplification attempts can regress correctness.

## `sources/llvm-project/clang/test/CodeGen/alloc-size-fnptr.c`
Purpose: ensures `alloc_size` propagates to call-site attributes for both direct calls and function-pointer calls, including typedef-annotated function pointer types. Important symbols/config: `my_malloc/my_calloc`, globals `malloc_function_pointer/calloc_function_pointer`, typedefs `my_malloc_fn_pointer_type/my_calloc_fn_pointer_type`, and attribute checks `allocsize(...)`; integration is frontend call-attribute synthesis from function type information. Risks/study notes: indirect-call parameter indexing differs from direct-call indexing, so pointer/typedef cases are easy to mishandle.

## `sources/llvm-project/clang/test/CodeGen/alloc-size.c`
Purpose: extensive regression suite for how `alloc_size` informs `__builtin_object_size` and `__builtin_dynamic_object_size` on direct calls, function pointers, casts, subobject pointers, zero sizes, overflow, signed types, and non-const pointer cases. Important symbols/config: `my_malloc/my_calloc`, `OBJECT_SIZE_BUILTIN`, global `gi`, struct `Data`, and tests `test1`-`test13` plus function-pointer variants; integration is frontend object-size reasoning based on known allocator semantics. Risks/study notes: overflow handling, signed arguments, and conservative fallback behavior are explicitly encoded and easy to accidentally “optimize” into wrong constants.

## `sources/llvm-project/clang/test/CodeGen/alloc-token-ignorelist.c`
Purpose: verifies alloc-token instrumentation respects ignorelists at both function and source-file granularity. Important symbols/config: `excluded_by_all`, `excluded_by_src`, `-fsanitize=alloc-token`, and comparison between direct `malloc` and `__alloc_token_malloc` calls under `CHECK-ALLOW/CHECK-FUN/CHECK-SRC`; integration is sanitizer instrumentation filtering. Risks/study notes: file and function matching must be independent and precise, otherwise instrumentation leaks into excluded regions or gets stripped too broadly.

## `sources/llvm-project/clang/test/CodeGen/alloc-token-inline.c`
Purpose: checks that alloc-token lowering still occurs when a malloc-like wrapper is inlined, and that metadata encodes the allocated type name. Important symbols/config: inline `wrapper`, `always_inline`, external helpers, call to `__alloc_token_malloc(..., 2689373973731826898)`, and metadata `!{!"int", i1 false}`; integration is sanitizer instrumentation after inlining plus metadata preservation. Risks/study notes: inlining can hide the original allocation context, so this guards the pass ordering and propagation of type-token metadata.

## `sources/llvm-project/clang/test/CodeGen/alloc-token-lower.c`
Purpose: tests alloc-token lowering across optimization levels and ABI modes, including no-sanitize escape hatches, standard libcalls, non-libcall malloc-attributed functions, and `malloc_span` returns. Important symbols/config: `test_malloc`, `no_sanitize_malloc`, `nonstandard_malloc`, `__size_returning_new`, flags `-fsanitize-alloc-token-fast-abi`, and metadata `!alloc_token`; integration is frontend+lowering pass coordination for sanitizer-generated wrapper names and attributes. Risks/study notes: default vs fast-ABI naming and the policy distinction between standard allocators and arbitrary malloc-attributed functions are both deliberate.

## `sources/llvm-project/clang/test/CodeGen/alloc-token-module-flags.c`
Purpose: verifies alloc-token-related frontend flags become LLVM module flags only when explicitly requested. Important symbols/config: `-falloc-token-mode=increment`, `-falloc-token-max=100`, `-fsanitize-alloc-token-fast-abi`, `-fsanitize-alloc-token-extended`, and `!llvm.module.flags`; integration is module-level configuration transport to later LLVM stages. Risks/study notes: absence is as important as presence here; default mode should not emit spurious flags.

## `sources/llvm-project/clang/test/CodeGen/alloc-token-nonlibcalls.c`
Purpose: checks alloc-token instrumentation for non-libcall allocators when extended mode is enabled, both before and after lowering. Important symbols/config: `custom_malloc`, `__kmalloc`, `CHECK-CODEGEN` vs `CHECK-LOWER`, and metadata `!{!"int", i1 false}`; integration is sanitizer support beyond libc allocation names. Risks/study notes: policy depends on extended mode, so changing defaults or recognizing nonstandard allocators too broadly would break this contract.

## `sources/llvm-project/clang/test/CodeGen/alloc-token.c`
Purpose: baseline alloc-token codegen test for standard malloc-like APIs and attached metadata on allocation calls. Important symbols/config: `aligned_alloc`, `malloc`, `calloc`, `realloc`, `reallocarray`, `memalign`, `valloc`, `pvalloc`, `posix_memalign`, `sink`, and metadata nodes for `"int"`/`"long"`; integration is sanitizer tagging of allocation sites without yet rewriting `posix_memalign`. Risks/study notes: the file documents a current gap (`FIXME: support posix_memalign`), so future work must change this test intentionally.

## `sources/llvm-project/clang/test/CodeGen/alloca.c`
Purpose: minimal smoke test that calling C library `alloca` and using the result lowers cleanly. Important symbols/config: declarations for `alloca`, `strcpy`, `puts`, and `main`; integration is ordinary function-call codegen, not builtin stack allocation expansion. Risks/study notes: intentionally tiny and non-assertive; mainly useful as a “does not crash” case.

## `sources/llvm-project/clang/test/CodeGen/allocs-fns-allocsize.c`
Purpose: checks Clang attaches `allocsize` function attributes to declarations of known allocation routines. Important symbols/config: declarations for `malloc/calloc/realloc/aligned_alloc/memalign` and wrapper callers; integration is builtin declaration annotation rather than call-site inference. Risks/study notes: argument indexing differs by API (`malloc` size at 0, `calloc` 0/1, others at 1), so declaration metadata must stay consistent with later object-size/alignment reasoning.

## `sources/llvm-project/clang/test/CodeGen/allow-ubsan-check-divergence.c`
Purpose: demonstrates that enabling and then “fully skipping” UBSan checks does not perfectly restore unsanitized optimized IR, specifically losing `nsw` on integer add. Important symbols/config: `overflow`, `-fsanitize=signed-integer-overflow`, `-fsanitize-skip-hot-cutoff`, `-fallow-runtime-check-skip-hot-cutoff`, and `CLEAN-O1` vs `UBSAN-O1`; integration is interaction between sanitizer insertion and later optimization. Risks/study notes: valuable as a behavioral warning test, not a correctness check for exact equivalence.

## `sources/llvm-project/clang/test/CodeGen/allow-ubsan-check-inline.c`
Purpose: checks how `llvm.allow.ubsan.check` decisions are duplicated or not under inlining, using pass remarks as the observable signal. Important symbols/config: `overflow`, `test`, `-Rpass=lower-allow-check`, `-fno-inline`, and count checks `NOINL-COUNT-1` vs `INLINE-COUNT-5`; integration is optimizer/pass-pipeline behavior for allowed-check lowering. Risks/study notes: remark-count tests are sensitive to inlining decisions, so they intentionally pin a specific policy.

## `sources/llvm-project/clang/test/CodeGen/allow-ubsan-check.c`
Purpose: comprehensive IR-pattern test for `llvm.allow.ubsan.check` integration with divide-by-zero, signed overflow, null, and local-bounds sanitizers in abort/trap/recover modes. Important symbols/config: functions `div`, `null`, `overflow`, `lbounds`, sanitizer option combinations, handler calls like `__ubsan_handle_*`, `llvm.ubsantrap`, profiling metadata, and `!nosanitize`; integration is sanitizer guard generation and control-flow shaping. Risks/study notes: this is dense but critical coverage for check gating, handler selection, branch weights, and metadata preservation across several sanitizer kinds.

## `sources/llvm-project/clang/test/CodeGen/always-inline.c`
Purpose: verifies `__always_inline__` causes an inline function body to disappear from emitted IR even when `-fno-inline` is passed. Important symbols/config: `bar`, inline `foo`, `i_want_bar`, and `CHECK-NOT: foo`; integration is frontend honoring of semantic always-inline over global inline disabling. Risks/study notes: this guards language-attribute semantics rather than LLVM optimizer heuristics.

## `sources/llvm-project/clang/test/CodeGen/always_inline.c`
Purpose: similar always-inline regression, but using clang driver invocations and `-disable-llvm-passes` to distinguish frontend inlining from later optimization. Important symbols/config: `f0`, `f1`, inline `f2/f3`, and `grep`-based checks that `@f0` is absent normally but present twice without LLVM passes; integration is frontend inliner behavior for `always_inline`. Risks/study notes: useful for separating frontend inlining guarantees from backend/optimizer effects.

## `sources/llvm-project/clang/test/CodeGen/amdgpu-abi-struct-coerce.c`
Purpose: large ABI characterization test for AMDGPU aggregate coercion, especially the rule that structs made only of sub-32-bit integers may be packed into integer registers, while floats/full-width ints preserve typed structure. Important symbols/config: many aggregate-return helpers across plain structs, nested structs, arrays, unions, bitfields, `_Bool`, `__fp16`, `__bf16`, vectors, and padding cases; integration is AMDGPU ABI lowering of parameter/return coercions. Risks/study notes: the file is essentially executable specification for a nuanced coercion algorithm; mixed-type and nested cases are the most regression-prone.

## `sources/llvm-project/clang/test/CodeGen/amdgpu-abi-version.c`
Purpose: verifies `__builtin_amdgcn_workgroup_size_x()` lowering differs between normal AMDHSA triple and `-llvm` environment triple, including use of `__oclc_ABI_version` and implicitarg/dispatch pointers. Important symbols/config: `foo`, `@__oclc_ABI_version`, intrinsics `llvm.amdgcn.implicitarg.ptr`, `dispatch.ptr`, `workgroup.id.x`, and range/invariant metadata; integration is ABI-version-sensitive builtin expansion. Risks/study notes: offsets into implicit argument blocks are ABI-contract material, so this file guards both version branching and environment-specific simplification.

## `sources/llvm-project/clang/test/CodeGen/amdgpu-address-spaces.cpp`
Purpose: checks C++ spelling of AMDGPU/OpenCL address-space attributes on globals and their use inside a kernel. Important symbols/config: globals `a`-`u`, `aaa`, `bbb`, attributes `opencl_global/generic/constant/local/private`, `address_space(N)`, `loader_uninitialized`, and kernel `foo`; integration is attribute-to-IR-address-space mapping and code object version metadata emission. Risks/study notes: both OpenCL named spaces and raw numeric spaces must map consistently, including unusual values like `999`.

## `sources/llvm-project/clang/test/CodeGen/amdgpu-builtin-is-invocable.c`
Purpose: tests target- and environment-dependent behavior of `__builtin_amdgcn_is_invocable`, producing either constant false/true control flow or SPIR-V specialization constants. Important symbols/config: `foo`, queried builtins `permlanex16`, `permlanex16_var`, `ashr_pk_i8_i32`, prefixes for `gfx900/gfx1010/spirv64`, and `llvm.spv.named.boolean.spec.constant`; integration is feature-predicate lowering for concrete AMDGPU vs SPIR-V environments. Risks/study notes: SPIR-V path intentionally keeps the predicate symbolic, so replacing it with constant folding would break specialization behavior.

## `sources/llvm-project/clang/test/CodeGen/amdgpu-builtin-processor-is.c`
Purpose: analogous to the previous file, but for `__builtin_amdgcn_processor_is("gfx...")`. Important symbols/config: `foo`, queried processor strings `gfx900/gfx906/gfx90c/gfx90a/gfx942`, concrete-target trap vs empty kernel behavior, and SPIR-V named boolean spec constants with metadata like `!"is.gfx900"`; integration is target-identity predicate lowering. Risks/study notes: accepted processor naming and SPIR-V symbolic metadata names are part of the observable contract.

## `sources/llvm-project/clang/test/CodeGen/amdgpu-feature-builtins-invalid-use.cpp`
Purpose: negative semantic test for misuse of AMDGPU feature predicate builtins/types. Important symbols/config: non-constructible `__amdgpu_feature_predicate_t`, invalid implicit bool conversions, invalid invocations of `__builtin_amdgcn_processor_is`/`__builtin_amdgcn_is_invocable`, and rich diagnostic text; integration is frontend type system and builtin argument validation. Risks/study notes: the diagnostics explicitly discourage converting predicates to plain bool because that defeats deferred target guarding semantics.

## `sources/llvm-project/clang/test/CodeGen/amdgpu-image-rsrc-type-debug-info.c`
Purpose: checks debug info for an AMDGPU image-resource local variable allocated in private address space. Important symbols/config: `__amdgpu_texture_t img`, private `alloca <8 x i32> ... addrspace(5)`, `addrspacecast`, and `#dbg_declare` with a `DW_OP_xderef` expression; integration is debug-info emission for special target resource types. Risks/study notes: debug metadata for non-default address spaces is easy to get wrong even when codegen itself is correct.

## `sources/llvm-project/clang/test/CodeGen/amdgpu-variadic-call.c`
Purpose: exhaustive ABI test for variadic calls on AMDGPU in C23, including scalar promotions, `_Float16`/`__fp16`/`__bf16`, vectors, structs, unions, and mixed packs. Important symbols/config: sinks `sink_0/1/2`, test functions `zero_varargs` through `multiple_two`, and explicit checks of promotion rules and aggregate coercions; integration is frontend call lowering for variadics on AMDGPU. Risks/study notes: half-type behavior is intentionally split (`_Float16` stays half, `__fp16` promotes to double), which is subtle and easy to regress.

## `sources/llvm-project/clang/test/CodeGen/amx_fp16.c`
Purpose: verifies the AMX FP16 intrinsic `_tile_dpfp16ps` lowers to the expected LLVM x86 intrinsic when the relevant target features are enabled. Important symbols/config: include `<immintrin.h>`, target features `+amx-tile +amx-int8 +amx-bf16 +amx-fp16`, and call to `llvm.x86.tdpfp16ps`; integration is x86 builtin header/frontend mapping. Risks/study notes: feature gating is essential; without the enabled target set this builtin should not be accepted.

## `sources/llvm-project/clang/test/CodeGen/annotations-builtin.c`
Purpose: checks `__builtin_annotation` lowering across scalar widths and pointer-int-pointer roundtrips, while ensuring unreachable code after `return` does not emit annotation calls. Important symbols/config: `foo`, globals `llfoo/intfoo/shortfoo/charfoo`, calls to `llvm.annotation.i{8,16,32,64}`, and pointer casts around annotated pointers; integration is builtin-to-intrinsic lowering and dead-code handling. Risks/study notes: pointer annotations rely on integer casts here, so target integer width assumptions are implicit.

## `sources/llvm-project/clang/test/CodeGen/annotations-decl-use-decl.c`
Purpose: verifies annotation metadata is emitted even when an annotated function declaration appears after an earlier use. Important symbols/config: forward-declared `foo`, global `xxx = (void*)foo`, annotated redeclaration `foo`, and `@llvm.global.annotations`; integration is deferred attribute attachment on declarations already referenced. Risks/study notes: this guards declaration merging order, not function body generation.

## `sources/llvm-project/clang/test/CodeGen/annotations-decl-use-define.c`
Purpose: same scenario as the previous test, but the later annotated declaration is also the definition. Important symbols/config: `foo`, `xxx`, annotation string `"bar"`, and `@llvm.global.annotations`; integration is declaration merging plus definition-time annotation emission. Risks/study notes: use-before-definition must not suppress global annotation metadata.

## `sources/llvm-project/clang/test/CodeGen/annotations-declaration.c`
Purpose: checks that annotations on a declaration-only function still produce global annotation metadata. Important symbols/config: annotated `int foo();`, `main`, and `@llvm.global.annotations`; integration is attribute serialization even without a visible definition. Risks/study notes: declaration-only cases are often omitted accidentally when annotation emission is tied to definitions.

## `sources/llvm-project/clang/test/CodeGen/annotations-field.c`
Purpose: verifies field-level `annotate` attributes turn into `llvm.ptr.annotation` calls when accessing/storing through struct members, including AMDGPU constant/global address-space differences. Important symbols/config: `struct foo { int v ... }`, global `gf`, two annotations `v_ann_0/v_ann_1`, and target prefixes `X86/AMDGPU`; integration is member-access instrumentation and metadata-string placement. Risks/study notes: global-field access on non-default address-space targets requires the correct addrspacecast and metadata pointer address space.

## `sources/llvm-project/clang/test/CodeGen/annotations-global.c`
Purpose: broad test for annotation metadata on globals, static locals, functions, and address-space-qualified globals, including r600/AS1 global-annotation layout. Important symbols/config: `sfoo`, `foo`, function `a`, static local `bar`, `addrspace1_var`, eleven expected annotation entries, and `addrspacecast` for AS1 globals; integration is `@llvm.global.annotations` construction across storage classes and target address spaces. Risks/study notes: both annotation ordering and the pointee address space of the annotations table are observable on some targets.

## `sources/llvm-project/clang/test/CodeGen/annotations-loc.c`
Purpose: checks that annotation location metadata records the source filename and line for a function annotation, across x86 and AMDGPU constant address spaces. Important symbols/config: function `foo`, artificial `#line` directives, filename string `t.c`, and annotation tuple containing `i32 1`; integration is source-location capture in global annotations. Risks/study notes: preprocessing/line-marker handling is the key subtlety here.

## `sources/llvm-project/clang/test/CodeGen/annotations-var.c`
Purpose: tests local-variable, undefined local, and parameter annotations via `llvm.var.annotation`, and ensures code after `return` does not emit stray instructions. Important symbols/config: annotated parameter `v` in `foo`, locals in `local`, `local_after_return`, `undef`, and multiple metadata strings `param_ann_*`, `localvar_ann_*`, `undefvar_ann_0`; integration is stack-slot annotation emission. Risks/study notes: annotations must be emitted in a valid basic block and merged correctly across redeclared parameter attributes.

## `sources/llvm-project/clang/test/CodeGen/arc/arguments.c`
Purpose: ABI characterization test for ARC target argument/return lowering across scalars, small structs/unions/bitfields, complex numbers, and register pressure cases. Important symbols/config: many functions `f0`-`f10`, `cplx1`-`cplx7`, `st2`-`st5`, `inreg`, `sret`, and struct coercions; integration is ARC calling convention lowering in Clang CodeGen. Risks/study notes: register allocation thresholds for aggregate coercion are target-specific and easily disturbed by ABI tweaks.

## `sources/llvm-project/clang/test/CodeGen/arc/struct-align.c`
Purpose: verifies ARC struct layout only requires 32-bit alignment for 64-bit fields. Important symbols/config: structs `s1/s2` with `double`/`long long`, and `f1/f2` returning `12`; integration is target ABI layout, not code generation shape. Risks/study notes: small but important because incorrect 64-bit alignment assumptions would change both layout and calling convention.

## `sources/llvm-project/clang/test/CodeGen/arithmetic-fence-builtin.c`
Purpose: tests `__arithmetic_fence` builtin lowering to `llvm.arithmetic.fence.*` under fast-math/reassociation, plus interactions with `-fprotect-parens`, vectors, complex numbers, and FMA recognition. Important symbols/config: `addit`, `addit1`, optionally `subit`, global `v`, and prefixes `CHECKFAST/CHECKPP/CHECKNP`; integration is frontend FP-expression fencing to limit reassociation/combination. Risks/study notes: the builtin should affect floating-point expressions only; the test explicitly rejects integer fencing and shows how fences block FMA formation.

## `sources/llvm-project/clang/test/CodeGen/arithmetic-fence-builtin.cpp`
Purpose: C++ template version of arithmetic-fence lowering, ensuring template instantiation preserves the fenced `fadd` path. Important symbols/config: template `addAF`, `addit(float,float)`, and instantiated function `_Z5addAFIfET_S0_S0_`; integration is C++ template CodeGen plus the same builtin lowering as the C test. Risks/study notes: verifies that the frontend emits the intrinsic inside the instantiated template body, not by some caller-side rewrite.

## `sources/llvm-project/clang/test/CodeGen/arm-aapcs-vfp.c`
Purpose: extensive ARM AAPCS-VFP ABI test for homogeneous aggregates, arrays, complex numbers, NEON multivectors, large/byval structs, and stack/GPR split edge cases, with AArch64 comparison points. Important symbols/config: `test_struct`, `test_array`, `test_complex*`, `test_big`, `test_neon`, `f33`, `test_vfp_stack_gpr_split_*`, and `arm_aapcs_vfpcc`; integration is frontend ABI lowering for hard-float ARM. Risks/study notes: homogeneous-aggregate classification and split rules are notoriously subtle, especially with padding, bitfields, and register exhaustion.

## `sources/llvm-project/clang/test/CodeGen/arm-aapcs-zerolength-bitfield.c`
Purpose: layout conformance test for zero-length bitfields under AAPCS on ARM, using compile-time `offsetof`/`sizeof` assertions across many structure patterns. Important symbols/config: structs `t1`-`t21` and negative-size-array assertions; integration is target layout logic in Sema/AST rather than emitted IR. Risks/study notes: zero-length bitfields strongly influence alignment and padding; these cases encode the AAPCS rulebook in executable form.

## `sources/llvm-project/clang/test/CodeGen/arm-abi-vector.c`
Purpose: tests ARM varargs ABI handling for many vector types and a struct containing a vector, across AAPCS, APCS-GNU, and Android. Important symbols/config: vector typedefs `__int2`, `__char3/5/9/19`, `__short3/5`, functions `varargs_vec_*`, `test_*`, `va_arg`, and target-specific alignment/representation checks; integration is frontend lowering of variadic arguments and `va_arg` access. Risks/study notes: this area mixes default promotions, target ABI rules, and vector size/alignment rounding, so target-specific drift is common.

## `sources/llvm-project/clang/test/CodeGen/arm-acle-coproc.c`
Purpose: preprocessor-level availability matrix for Arm ACLE coprocessor intrinsics across ARM/Thumb architecture versions. Important symbols/config: functions invoking `__arm_cdp`, `ldc`, `mcr`, `mrrc`, etc., many `RUN` triples, and checks for builtin macro expansions being present or absent; integration is header/frontend gating of ACLE builtins by architecture. Risks/study notes: this is about availability, not codegen; architecture-version tables must stay synchronized with ACLE expectations.

## `sources/llvm-project/clang/test/CodeGen/arm-apcs-zerolength-bitfield.c`
Purpose: counterpart to the AAPCS test, but encoding APCS-GNU’s rule that zero-length bitfields force 4-byte alignment regardless of base type. Important symbols/config: same `t1`-`t21` style offset/size assertions; integration is target ABI layout divergence between APCS-GNU and AAPCS. Risks/study notes: especially useful because many patterns differ from the AAPCS file by only a few offsets, making accidental rule sharing visible.

## `sources/llvm-project/clang/test/CodeGen/arm-arguments.c`
Purpose: broad return/argument ABI regression test comparing ARM APCS-GNU and AAPCS for small structs, unions, empty members, complex types, aligned/byval structs, and Neon interactions. Important symbols/config: functions `f0`-`f35`, numerous small aggregate types, and checks for direct returns vs `sret`/`byval`; integration is frontend ABI lowering under two ARM ABIs. Risks/study notes: many cases encode historical bugs/PRs, so even seemingly redundant structs target specific classification edge cases.

## `sources/llvm-project/clang/test/CodeGen/arm-asm-deprecated.c`
Purpose: diagnostics test that deprecated ARM asm instruction `setend` warns or errors depending on `-Werror`. Important symbols/config: function `set_endian`, inline asm `"setend be"`, `WARN` macro, and expected note pointing into instantiated assembly; integration is assembler diagnostic surfacing through Clang. Risks/study notes: useful for ensuring deprecation diagnostics still report source and instantiated-asm context correctly.

## `sources/llvm-project/clang/test/CodeGen/arm-asm-diag.c`
Purpose: verifies Clang reports all invalid scalar-to-vector inline-asm constraint conversions rather than stopping after the first issue. Important symbols/config: Neon type `int64x2x4_t`, function `t1`, `%q[...]` asm operands, four expected warnings and four backend errors; integration is inline-asm operand validation and diagnostic recovery. Risks/study notes: multi-error continuation is the main behavior under test.

## `sources/llvm-project/clang/test/CodeGen/arm-asm-variable.c`
Purpose: tests named register variables in inline asm and correct mapping of hardcoded ARM register names into LLVM asm constraints. Important symbols/config: `foo` with `register uint32_t rl asm("r1")`, `rh asm("r2")`, `ldrexd`, and `bar` using `rn asm("r14")`; integration is frontend support for register variables and inline asm operand naming. Risks/study notes: register-name translation and tied early-clobber constraints must remain stable for correct machine register selection.

## `sources/llvm-project/clang/test/CodeGen/arm-asm-warn.c`
Purpose: ensures ARM inline asm emits size-mismatch warnings for vector outputs while not warning on unrelated scalar cases. Important symbols/config: `t1` with ordinary asm, `t2` with `vldm` into Neon vectors, and expected warnings on `=r` constraints for vector values; integration is frontend asm constraint checking quality. Risks/study notes: warning selectivity matters; over-warning on legal scalar cases would be noisy.

## `sources/llvm-project/clang/test/CodeGen/arm-asm.c`
Purpose: checks ARM-specific inline asm constraints and modifier handling in generated IR/asm strings. Important symbols/config: `t1` using `"Uv"` with `flds s15`, and `even_reg_constraint_Te` / `odd_reg_constraint_To`; integration is ARM backend constraint parsing and frontend string lowering. Risks/study notes: specialized constraints like `Te/To/Uv` are easy to break when updating constraint tables.

## `sources/llvm-project/clang/test/CodeGen/arm-atomics-m.c`
Purpose: verifies `__atomic_*` builtins on Thumbv7-M/Cortex-M3 lower to LLVM atomicrmw/load/store IR for both 32-bit and 64-bit objects. Important symbols/config: globals `i/l`, enum `memory_order`, function `test_presence`; integration is builtin lowering to target-independent LLVM atomics on a microcontroller target. Risks/study notes: 64-bit alignment and legality on M-profile are the key stress points.

## `sources/llvm-project/clang/test/CodeGen/arm-atomics-m0.c`
Purpose: same atomics presence test for Thumbv6-M/Cortex-M0. Important symbols/config: identical `i/l`, `memory_order`, and `test_presence`; integration is ensuring even the more restricted M0 target still gets correct LLVM atomic IR emission. Risks/study notes: backend lowering may later expand these differently, but frontend must still emit the semantic atomic operations.

## `sources/llvm-project/clang/test/CodeGen/arm-atomics.c`
Purpose: general ARM atomics regression across Thumbv7, ARMv6, and OpenBSD ARM, checking consistent LLVM atomic IR emission. Important symbols/config: same `__atomic_fetch_add/sub/load/store` coverage on `int` and `long long`; integration is baseline atomic builtin codegen on non-M-profile ARM. Risks/study notes: this mostly guards target-triple-specific regressions in builtin availability or emitted alignment.

## `sources/llvm-project/clang/test/CodeGen/arm-be-result-return.c`
Purpose: checks big-endian ARM composite return packing for small structs/unions per AAPCS section 5.4: returned as if loaded from memory into `r0`. Important symbols/config: union `Us`, struct `Ss`, `callee_*` and `caller_*`, and IR patterns involving `zext`, `shl`, `lshr`, `trunc`; integration is ABI-correct small aggregate return packing/unpacking on big-endian ARM. Risks/study notes: endianness-sensitive packing bugs here are subtle and often only show up in cross-module calls.
