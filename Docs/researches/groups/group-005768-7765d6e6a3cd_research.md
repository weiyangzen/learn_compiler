## `sources/llvm-project/clang/test/CodeGen/init.c`
Purpose: broad CodeGen regression suite for C initializers, especially designated ranges, compound literals, huge aggregates, flexible array members, memset/memcpy lowering, and padding/bitfield correctness. Key symbols are globals `v1`, `v2`, `huge_array`, `huge_struct`, `large_array_with_zeroes*`, plus functions `test8`-`test14` that assert when Clang should synthesize `llvm.memset` or `llvm.memcpy` instead of scalar stores. Dependencies are `%clang_cc1 -emit-llvm` and `FileCheck`, with IR shape checks for aggregate constants and intrinsic calls. Integration role: guards `CGExprConstant`/aggregate-init lowering and ABI-sensitive layout decisions in IR. Risks/study notes: very dense coverage; the important pattern is “partial initializer + large zero tail” should become compact constants or bulk zeroing, while bitfields, flexible array members, and recursive/union cases must still preserve exact layout.

## `sources/llvm-project/clang/test/CodeGen/inline-asm-aarch64-flag-output.c`
Purpose: verifies AArch64 inline asm flag-output constraints map to LLVM asm result tuples correctly. Each `test_cc*` function uses `asm("ands ...": [a] "+r"(a), "=@ccXX"(*b))` and checks the emitted constraint string `={@cc...}`. Dependency surface is target triple `aarch64`, GNU inline asm parsing, and LLVM IR inline-asm tuple returns. Integration role: protects Clang’s lowering of AArch64 condition-code outputs for all named flag aliases. Risk: easy to regress alias spellings or tuple ordering because every function is structurally identical except constraint spelling.

## `sources/llvm-project/clang/test/CodeGen/inline-asm-immediate-ubsan.c`
Purpose: ensures inline-asm immediates remain constants even when signed-overflow sanitizer is enabled. Important cases are `"i"` and `"I"` constraints in `test_inlineasm_i`/`test_inlineasm_I`, using `1 + 1` and a `static const int N` expression. Dependency is UBSan-enabled CodeGen; the test specifically rejects lowering the immediate through overflow-check intrinsics. Integration role: keeps constant-expression emission on the asm operand path separate from sanitizer instrumentation. Risk/study note: `"I"` is stricter than `"i"`, so the test validates both symbolic and strict-immediate behavior.

## `sources/llvm-project/clang/test/CodeGen/inline-asm-intel.c`
Purpose: checks that Intel-syntax inline asm is accepted and emitted in either ATT or Intel output form, including MS-compat mode. Key coverage is function `f`, which references intrinsic headers and mixes raw Intel asm, explicit `.att_syntax`, and style-reset behavior. Dependencies include x86 registered target support, `-inline-asm=intel`, `-mllvm -x86-asm-syntax=...`, feature flags (`+hreset`, `+pconfig`, `+sgx`), and system intrinsic headers. Integration role: couples parser acceptance, printer style selection, and header-provided inline asm compatibility. Risk: state leakage across asm statements is intentionally tested; Clang scopes `.att_syntax` per statement unlike GCC.

## `sources/llvm-project/clang/test/CodeGen/inline-asm-mixed-style.c`
Purpose: validates mixed MS-style `__asm` blocks and GNU-style `__asm__` statements in the same TU under `-fasm-blocks`. `f` alternates block asm, volatile asm, and asm goto while checking final assembly spelling. Dependency surface is x86 backend, freestanding mode, and MS asm block support. Integration role: ensures parser/lowering coexistence for legacy MS syntax plus GNU syntax. Risk: asm-goto and volatility variants often have separate parser paths, so mixed-style regressions are plausible.

## `sources/llvm-project/clang/test/CodeGen/inline-asm-mrv.c`
Purpose: regression for multi-result-value inline asm avoiding unnecessary allocas under optimization. `sad16_sse2` has one asm with multiple tied `+r` operands and another returning `ret` through `"=r"`. Dependency is optimized LLVM IR generation with a grep assertion that no `alloca` remains. Integration role: protects register-only lowering for inline asm outputs and tied operands. Risk: tuple/result destructuring regressions could silently reintroduce stack temporaries.

## `sources/llvm-project/clang/test/CodeGen/inline-asm-output-variant.c`
Purpose: tests output assembly variant selection independently from inline-asm input syntax. It checks ATT input under `--output-asm-variant=0/1` and Intel input with `-inline-asm=intel`, ensuring emitted assembly is normalized to requested variant. Dependencies are x86 printer variants and preprocessor-controlled source strings. Integration role: covers the backend printer contract rather than parser acceptance. Risk/study note: global-scope asm and function-scope asm are both covered.

## `sources/llvm-project/clang/test/CodeGen/inline-asm-size-zero.c`
Purpose: negative test for invalid inline-asm output tied to an incomplete array object. `foo` declares `extern long bar[];` and uses `"=r"(bar)`, expecting `output size should not be zero`. Dependency is semantic checking during `-S -verify`. Integration role: protects type-size validation before CodeGen. Risk is narrow but ABI-relevant: incomplete types must not be treated as zero-width outputs.

## `sources/llvm-project/clang/test/CodeGen/inline-asm-systemz-flag-output.c`
Purpose: verifies SystemZ `"=@cc"` outputs become bounded integer results with optimizer-visible range assumptions. `test`, `test_low_high_transformation`, and `test_equal_high_transformation` check tuple extraction, `llvm.assume` on condition-code range, and subsequent simplifications. Dependencies are `s390x-linux`, `-O2`, and generated `FileCheck` assertions. Integration role: ties Clang inline-asm lowering to LLVM optimization opportunities on non-boolean flag domains. Risk: result range is 0..3, not boolean; optimizer assumptions are part of the contract.

## `sources/llvm-project/clang/test/CodeGen/inline-asm-x86-flag-output.c`
Purpose: exhaustive x86 coverage for `=@cc...` output constraints and associated clobber handling. The many `test_cc*` functions check emitted constraint spellings and memory operands, while `check_no_clobber_conflicts` verifies explicit clobbers like `"cx"` do not conflict with flag outputs, and `test_assume_boolean_flag` checks boolean-range assumptions for paired outputs. Dependencies are x86_64 GNU target and LLVM inline-asm tuple emission. Integration role: protects a large alias table for x86 condition codes and correctness of assumed result ranges. Risk: these aliases are easy to mis-map; the tests are repetitive by design to pin every spelling.

## `sources/llvm-project/clang/test/CodeGen/inline-builtin-asm-name.c`
Purpose: regression for inline builtin wrappers that also carry an `__asm__` alternate symbol name. The important symbols are `vsnprintf` declared as `__asm__("_asm_func_name")`, the generated internal helper `"_asm_func_name.inline"`, and the call through `__mingw_vsnprintf`. Dependencies are MinGW/i686 Windows naming conventions and disabled LLVM opts to keep helper structure visible. Integration role: checks Clang’s inline-builtin emission does not lose asm renaming or collide with real declarations. Risk: symbol naming is ABI-facing and Windows leading-underscore decoration matters.

## `sources/llvm-project/clang/test/CodeGen/inline-builtin-comdat.c`
Purpose: ensures inline builtins are not emitted using `.inline` helpers when linkage is ODR-like on Windows. `frexpl` is an always-inline wrapper around `frexp`, and the test asserts the `.inline` helper name never appears. Dependency is x86_64-windows IR emission with LLVM passes disabled. Integration role: protects comdat/linkage handling for inline builtins under MS ABI. Risk: emitting helper clones for odr linkage would create duplicate or malformed symbols.

## `sources/llvm-project/clang/test/CodeGen/inline-optim.c`
Purpose: checks semantic effect of `-fno-inline-functions`, `-finline-hint-functions`, and `-finline-functions`. Key symbols are `inline_hint`, `inline_no_hint`, `inline_always`, and `foo`, with FileCheck distinguishing which calls remain. Dependencies are optimization flags on i686 Windows target. Integration role: validates frontend emission of inline-related attributes that steer LLVM inlining. Study note: `always_inline` is expected to inline regardless, hinted inline only with `-finline-hint-functions`, and ordinary functions only with full `-finline-functions`.

## `sources/llvm-project/clang/test/CodeGen/inline-stacksize.c`
Purpose: tests that `-finline-max-stacksize=64` becomes a function attribute in emitted IR. Only `foo` matters, and the attribute check distinguishes default vs explicit flag. Dependency is `-O2` plus IR attribute emission. Integration role: protects option plumbing from driver/frontend into IR metadata/attributes consumed later by inliner heuristics. Risk is mostly configuration loss.

## `sources/llvm-project/clang/test/CodeGen/inline.c`
Purpose: large matrix test for C89/GNU89, C99, C++, and MS C inline linkage semantics. Important symbols are `ei`, `foo`, `bar`, `gnu_inline`, `gnu_ei_inline`, `test1`-`testC`, and `strlcpy`, with different `available_externally`, `linkonce_odr`, or full definitions expected per language mode. Dependencies are language standard flags, C++ mangling, and Win32 MS inline rules. Integration role: this is core linkage/ODR coverage for inline semantics in Clang CodeGen. Risk/study note: subtle differences between `inline`, `extern inline`, and `gnu_inline` are the point; do not generalize across modes.

## `sources/llvm-project/clang/test/CodeGen/inline2.c`
Purpose: smaller focused matrix for redeclaration ordering of `inline`, `extern inline`, and ordinary definitions across GNU89 vs C99. Functions `f0`-`f9`, `fA`, `fB`, and `test_all` exercise combinations that should become either normal definitions or `available_externally`. Dependency is Darwin/i386 CodeGen with no LLVM opts. Integration role: protects redeclaration-merging logic in the frontend. Risk: source-order-sensitive bugs are common here.

## `sources/llvm-project/clang/test/CodeGen/instrument-functions.c`
Purpose: checks frontend-added function instrumentation attributes for `-finstrument-functions` and `-finstrument-function-entry-bare`. `test1` should carry entry/exit instrumentation attributes; `test2` is excluded by `no_instrument_function`. Dependencies are debug info enabled IR emission and attribute-only checking. Integration role: ensures frontend policy is encoded in function attrs rather than late rewriting. Risk: missing exclusion on annotated functions would be user-visible and recursive.

## `sources/llvm-project/clang/test/CodeGen/int-to-pointer.c`
Purpose: minimal smoke test that integer-to-pointer cast CodeGen succeeds. `test` returns `(void *)i` on an `int`. Dependency is only `-emit-llvm`. Integration role: basic cast lowering sanity check. Risk/study note: no assertions are present; this mostly guards against crashes.

## `sources/llvm-project/clang/test/CodeGen/integer-overflow.c`
Purpose: regression suite for signed-overflow semantics under default, `-fwrapv`, `-ftrapv`, sanitizer, and trap-handler modes. `test1` checks `add/sub/mul/neg`, preinc/predec, pointer increment, narrow signed-char/short behavior, and `__builtin_frame_address` non-instrumentation. Dependencies are multiple compile modes and `FileCheck` prefixes comparing `nsw`, plain ops, overflow intrinsics, and handler calls. Integration role: central coverage for frontend overflow policy decisions before optimization. Risk: pointer overflow is intentionally orthogonal (`-fwrapv-pointer`), and promotions for `char`/`short` avoid false overflow instrumentation.

## `sources/llvm-project/clang/test/CodeGen/intel_ocl_bicc.c`
Purpose: verifies the `intel_ocl_bicc` calling convention survives in declarations and calls. `f1` is declared with the attribute and called from `f2`; checks expect `intel_ocl_bicc` in IR. Dependency is x86/x86_64 unknown targets. Integration role: calling convention propagation from AST attributes to IR ABI. Risk is ABI breakage if attribute is dropped on either declaration or call site.

## `sources/llvm-project/clang/test/CodeGen/invalid_global_asm.c`
Purpose: negative diagnostic test for invalid global asm on ARM/ThinLTO paths. The module-level `__asm__(".Lfoo: movw r2, #:lower16:.Lbar - .Lfoo");` requires Armv6T2 and should fail cleanly once, including via driver invocation. Dependencies are ARM target registration, object emission, LTO, and driver path. Integration role: checks whole-pipeline diagnostic fidelity for target-invalid global asm. Risk: duplicate diagnostics or driver/cc1 mismatches are explicitly guarded against.

## `sources/llvm-project/clang/test/CodeGen/isfpclass.c`
Purpose: validates lowering of `__builtin_isfpclass` and related builtins across scalar/vector FP types and strict-FENV mode. Important functions compare fast lowering (`fcmp`, `fabs`) versus strict lowering through `llvm.is.fpclass.*`, covering masks like finite, NaN, SNaN, zero, and wrappers `__builtin_isnan/isinf/isfinite/isnormal`. Dependencies are AArch64, optimization, vector ext types, and strict floating-point environment handling. Integration role: ties semantic builtins to either canonical compares or target-independent intrinsics depending on FP mode. Risk/study note: strict mode intentionally suppresses algebraic rewrites.

## `sources/llvm-project/clang/test/CodeGen/issue155126.c`
Purpose: regression for C23 enum underlying type `bool` and assignment from `(bool) nullptr`. `enum e : bool { b = true };` and `foo` check storage as `i8` and null-pointer-to-bool conversion to zero. Dependencies are `-std=c23` and optional new constant interpreter. Integration role: covers newer C23 enum typing in CodeGen. Risk is niche but ABI-visible because underlying enum size changes.

## `sources/llvm-project/clang/test/CodeGen/kcfi-arity.c`
Purpose: verifies `-fsanitize-kcfi-arity` sets the expected module metadata and feature macro. There is no behavioral code beyond the feature check and metadata assertion `!"kcfi-arity", i32 1`. Dependencies are KCFI-enabled C and C++ compilation. Integration role: option-plumbing test for KCFI arity mode. Risk is configuration drift rather than IR logic.

## `sources/llvm-project/clang/test/CodeGen/kcfi-generalize.c`
Purpose: checks KCFI type hashing when pointer generalization is enabled for indirect-call signatures. Functions `f`, `f2`, `f3`, `g`, and transparent-union `uni` compare generalized vs ungeneralized hashes and emitted `!kcfi_type` metadata. Dependencies are `-fsanitize=kcfi`, trap mode, and `-fsanitize-cfi-icall-generalize-pointers`. Integration role: protects the signature canonicalization stage feeding KCFI hashes. Risk/study note: `const char*` and `char**` are intentionally canonicalized differently from `const int*` unless generalization is enabled.

## `sources/llvm-project/clang/test/CodeGen/kcfi-hash.c`
Purpose: verifies selectable hash algorithm metadata for KCFI. `foo` exists only to force a module, and checks assert default/explicit `xxHash64` versus `FNV-1a` metadata strings. Dependency is KCFI plus `-fsanitize-kcfi-hash=...`. Integration role: option-to-metadata plumbing. Risk is small but cross-tooling relevant if downstream expects a particular hash kind.

## `sources/llvm-project/clang/test/CodeGen/kcfi-normalize.c`
Purpose: tests experimental KCFI integer normalization for cross-language indirect-call compatibility. `foo`, `bar`, `baz`, and transparent-union `uni` assert stable normalized hashes and call-site `"kcfi"(i32 ...)` operands, with a C/C++ difference for the union case. Dependencies are KCFI and `-fsanitize-cfi-icall-experimental-normalize-integers`. Integration role: protects signature canonicalization independent of source-language integer spelling. Risk: normalization changes hashes, so regressions break compatibility rather than local correctness.

## `sources/llvm-project/clang/test/CodeGen/kcfi.c`
Purpose: core KCFI CodeGen suite for direct metadata emission, indirect-call checks, weak `__kcfi_typeid_*` module asm, ifunc support, and C++ member function pointers. Important symbols are `f1`-`f6`, `call`, `__call` (opt-out via `no_sanitize("kcfi")`), `ifunc1/2`, and `A::f`. Dependencies are KCFI, optional patchable entry offset, C vs C++ mode, and ifunc support. Integration role: this is the main ABI and IR contract test for KCFI. Risk/study note: address-taken declarations get typeid symbols; non-address-taken locals do not.

## `sources/llvm-project/clang/test/CodeGen/keep-persistent-storage-variables.cpp`
Purpose: checks `-fkeep-persistent-storage-variables` preserves otherwise-discardable globals/statics/thread-locals by adding them to `llvm.used`/`llvm.compiler.used`. Important symbols include `g1`-`g6`, TLS vars `tl1`-`tl5`, local statics in `test3`/`test5`, `ST::s6`, anonymous union `v7`, and structured binding backing storage `v8`. Dependencies are C++ IR emission on ELF and AIX/XCOFF. Integration role: keeps persistent storage visible for tooling or interactive environments. Risk: coverage includes uncommon entities like structured-binding storage and anonymous namespaces.

## `sources/llvm-project/clang/test/CodeGen/keep-static-consts.cpp`
Purpose: verifies `-fkeep-static-consts` retains internal constants and places them in `llvm.compiler.used`. Key symbols are `srcvers`, `srcvers2`, `N`, and externally visible `b`. Dependency is C++ IR emission on x86_64 Linux. Integration role: prevents constant folding/elision from dropping user-requested symbols. Risk is straightforward retention policy.

## `sources/llvm-project/clang/test/CodeGen/kmsan-param-retval.c`
Purpose: tests KMSAN parameter metadata checks versus `noundef` analysis and eager-check settings. `bar(int x)` is simple, but the FileCheck logic distinguishes whether parameter shadow/origin loads remain under `-no-enable-noundef-analysis`, `-fno-sanitize-memory-param-retval`, or `-msan-eager-checks`. Dependencies are `-fsanitize=kernel-memory`, optimization, and KMSAN runtime conventions such as `__msan_get_context_state`. Integration role: protects frontend/IR contracts around when parameter-definedness can be assumed. Risk: the same source validates several policy modes, so reading the check prefixes is essential.

## `sources/llvm-project/clang/test/CodeGen/kr-func-promote.c`
Purpose: verifies old-style K&R function definitions undergo correct default argument promotions in IR. `a(x) short x;` must accept `i32`, and `b(f) float f;` must accept promoted `double` then truncate/store to `float`. Dependency is i386 unknown target. Integration role: legacy C parsing meets ABI-correct CodeGen. Risk/study note: the promoted IR signature, not the source spelling, defines calling convention compatibility.

## `sources/llvm-project/clang/test/CodeGen/kr-style-block.c`
Purpose: smoke test that K&R-style formatting around a block literal does not break CodeGen with `-fblocks`. `main` passes `^(){}` to `foo`. Dependencies are blocks support and LLVM IR emission. Integration role: parser/CodeGen stability for blocks in older C syntax contexts. Risk is mostly crash-resistance.

## `sources/llvm-project/clang/test/CodeGen/label-array-aggregate-init.c`
Purpose: verifies blockaddress constants can appear inside aggregate compound literals. `main` forms `(void *[]){ &&L, 0, 0 }` and passes it to `receivePtrs`; the global constant `@constinit` should contain `blockaddress(@main, %L)`. Dependency is MSVC x86_64 triple plus labels-as-values extension. Integration role: tests constant lowering for label addresses in aggregate initializers. Risk: blockaddress constants are backend-sensitive and easy to mishandle in constant folding.

## `sources/llvm-project/clang/test/CodeGen/labeled-break-continue.c`
Purpose: C2y regression suite for labeled `break`/`continue` across `while`, `for`, `do`, nested loops, and switch. Functions `f1`-`f7` assert exact CFG structure with label blocks like `l1`, `l2`, etc. Dependencies are `-std=c2y`, IR emission, and precise control-flow lowering. Integration role: protects new language-feature semantics at the CFG level. Risk/study note: the test is about jump targets, not values; nested labeled control transfer is the main edge case.

## `sources/llvm-project/clang/test/CodeGen/lanai-arguments.c`
Purpose: verifies Lanai ABI lowering for scalar, struct, union, enum, bitfield, and sret cases. Important functions `f0`-`f10` check `inreg` passing, coercions, and sret returns for small aggregates. Dependency is Lanai target-specific ABI lowering. Integration role: backend ABI contract coverage for a niche target. Risk: enums use underlying type width, unions/bitfields are coerced, and return strategy changes with aggregate shape.

## `sources/llvm-project/clang/test/CodeGen/lanai-regparm.c`
Purpose: checks Lanai `-mregparm 4` and per-function `regparm(0)` attribute override. `f0` calls `f1` with first four ints `inreg`, while `f2` receives normal arguments due to explicit override. Dependency is Lanai target and regparm option handling. Integration role: option/attribute interaction for calling convention lowering. Risk is ABI breakage if override precedence changes.

## `sources/llvm-project/clang/test/CodeGen/large-data-threshold.c`
Purpose: validates `-mlarge-data-threshold` metadata emission and its effect on x86_64 medium/large code model addressing. `static int i; int f(){ return i; }` is enough to distinguish `movabsq` usage in assembly and metadata presence in IR. Dependencies are x86 target registration, code model selection, and assembly output. Integration role: option plumbing from frontend to backend large-data handling. Risk: only medium/large models should care; small model must omit the metadata.

## `sources/llvm-project/clang/test/CodeGen/libcall-declarations.c`
Purpose: giant declaration-attribute audit for standard math/complex libcalls under normal and `-fmath-errno` modes. The `use[]` table forces emission of declarations for dozens of functions, and FileCheck asserts `nounwind`, `willreturn`, and `memory(...)` properties, plus which functions lose pure/readnone-like attributes when errno semantics apply. Dependencies are C and C++ modes, Darwin/x86_64 targets, complex ABI lowering, and libcall knowledge in Clang. Integration role: ensures frontend-built declarations carry precise optimizer-visible attributes. Risk/study note: this file is about declaration quality, not call lowering; `lgamma` and many complex funcs are intentionally not `memory(none)`.

## `sources/llvm-project/clang/test/CodeGen/libcalls-complex.c`
Purpose: checks whether `creal*`/`cimag*` calls are preserved or folded to direct IR extraction depending on builtin availability. Functions `test_creal`, `test_creall`, `test_crealf`, `test_cimag`, `test_cimagl`, `test_cimagf` distinguish `-fno-builtin`/per-builtin disables from default behavior. Dependencies are complex-number CodeGen on i386. Integration role: protects builtin simplification policy for complex accessors. Risk: ABI differences around complex representation make these simplifications target-sensitive.

## `sources/llvm-project/clang/test/CodeGen/libcalls-d.c`
Purpose: XFAIL test documenting intended libcall simplification behavior for `exp2(double)` under optimization and errno settings. `t4` calls `exp2(x)` from `unsigned char`. Dependencies are not yet supported by Clang, hence `XFAIL`. Integration role: serves as a placeholder/spec for future behavior. Risk/study note: not actionable as a passing regression today.

## `sources/llvm-project/clang/test/CodeGen/libcalls-fno-builtin.c`
Purpose: ensures global `-fno-builtin` and per-function `-fno-builtin-foo` disable builtin folding and attach `nobuiltin` attributes to calls. Functions `t1`-`t26` cover math, string, and stdio APIs; assembly checks ensure calls remain visible even at `-O3`. Dependencies are frontend builtin knowledge and call-site attribute emission. Integration role: protects opt-out controls for users relying on exact libc calls. Risk: the attribute list in the individual mode is long and exact; dropping one name silently weakens the guarantee.

## `sources/llvm-project/clang/test/CodeGen/libcalls-ld.c`
Purpose: XFAIL sibling of `libcalls-d.c` for `long double exp2l`. `t4` exists to specify desired behavior around math errno and optimization. Dependencies are long-double support and libcall simplification. Integration role: future-facing expected behavior documentation. Risk: same as above; currently non-passing by design.

## `sources/llvm-project/clang/test/CodeGen/libcalls.c`
Purpose: verifies builtin lowering of `sqrt*`, `pow*`, `fma*`, and several math functions to either libcalls or LLVM intrinsics depending on `-fmath-errno` and fast-math settings. `test_sqrt`, `test_pow`, `test_fma`, and `test_builtins` are the anchors; checks also assert resulting declaration attributes. Dependencies are i386 target, errno policy, and fast-math flags. Integration role: central regression test for libcall-vs-intrinsic selection plus attribute quality. Risk/study note: `-fmath-errno` forces libcalls for errno-observable functions; fast math adds flags like `reassoc`/`afn`.

## `sources/llvm-project/clang/test/CodeGen/lifetime-sanitizer.c`
Purpose: checks that lifetime markers are emitted at `-O0` only when certain sanitizers are enabled. `foo` has branch-local arrays `A[10]` and `A[20]`, and checks compare plain `-O0` against ASan/KASan/MSan/HWASan/MemTag builds. Dependencies are multiple sanitizer modes and disabled LLVM passes. Integration role: protects sanitizer-driven scope/lifetime instrumentation policy. Risk: lifetime markers are otherwise suppressed at `-O0`, so sanitizer exceptions are deliberate.

## `sources/llvm-project/clang/test/CodeGen/lifetime.c`
Purpose: validates ordinary optimization-driven lifetime marker insertion, including through an always-inline helper. `helper_no_markers` allocates `char a`; `lifetime_test` calls it and checks markers appear around the inlined lifetime. Dependencies are Clang driver `-O0..-O3` and LLVM lifetime intrinsics. Integration role: ensures frontend lifetime emission composes with inlining. Risk: markers should not appear at `-O0`, and helper-local scopes must survive inlining correctly.

## `sources/llvm-project/clang/test/CodeGen/lifetime2.c`
Purpose: exercises when lifetime markers are omitted because gotos, switches, computed gotos, or backward jumps can bypass declarations. Functions include `foo`, `no_goto_bypass`, `goto_bypass`, `no_switch_bypass`, `switch_bypass`, `indirect_jump`, and `jump_backward_over_declaration`. Dependencies are `-O2`, optional `-disable-lifetime-markers`, and precise CFG-sensitive lifetime analysis. Integration role: protects conservative marker placement to avoid incorrect lifetime end/start around re-entered scopes. Risk/study note: this file is mostly about bypass analysis, not simple stack allocation.

## `sources/llvm-project/clang/test/CodeGen/lifetime3.cpp`
Purpose: C++ analogue of lifetime-bypass testing, focused on C++17 switch init-statements. `no_switch_bypass` and `switch_bypass` ensure lifetime markers for switch init variable `b` and case-local objects are only emitted when control flow is safe. Dependencies are C++ CodeGen and `-O2`. Integration role: extends lifetime-bypass logic to C++ scope constructs. Risk: switch init-statement lifetime is a separate scope from case-local variables.

## `sources/llvm-project/clang/test/CodeGen/link-bitcode-file.c`
Purpose: tests `-mlink-bitcode-file` linking of external LLVM bitcode during cc1 compilation, including multiple files, duplicate-definition failure, missing-file failure, and LLVM-IR input handling. Important symbols are `f`, `f2`, and `g`, with `BITCODE`/`BITCODE2` preprocessor modes producing the linkable modules. Dependencies are bitcode emission/loading and LTO-style module linking inside cc1. Integration role: protects cross-module IR linking infrastructure and diagnostics. Risk: symbol multiply-defined diagnostics and file-open failures are part of the expected user contract.

## `sources/llvm-project/clang/test/CodeGen/link-builtin-bitcode.c`
Purpose: checks AMDGPU builtin bitcode linking merges functions/globals and retargets attributes to the current `target-cpu`. Important symbols are `no_attr`, `attr_in_target`, `attr_not_in_target`, `attr_incompatible`, and global `x`, with checks on merged `target-features`. Dependencies are AMDGCN target, builtin bitcode linking, per-function `target(...)` attrs, and CPU retargeting. Integration role: protects device-library linking semantics and feature reconciliation. Risk/study note: “compatible”, “extend”, and “incompatible” functions intentionally produce different post-link feature sets.

## `sources/llvm-project/clang/test/CodeGen/linkage-redecl.c`
Purpose: regression for linkage after redeclaration. `test2_i` is `static` but referenced via inner `extern int test2_i;`, and `f` is first declared `static` then defined as `extern`, yet must retain internal linkage per C99 6.2.2p3. Dependencies are ordinary C linkage rules and IR linkage emission. Integration role: protects redeclaration-merging semantics that are ABI visible. Risk: mistaken externalization would change symbol visibility.

## `sources/llvm-project/clang/test/CodeGen/linker-option.c`
Purpose: verifies `--linker-option=/include:foo` becomes `!llvm.linker.options` metadata on Windows. The source body is minimal (`int f(void);`) because only metadata matters. Dependency is i686 Win32 target. Integration role: command-line option plumbing into IR module metadata. Risk is configuration loss rather than semantic miscompile.

## `sources/llvm-project/clang/test/CodeGen/linking-bitcode-postopt.cpp`
Purpose: tests pipeline construction for `-mlink-builtin-bitcode-postopt`. It checks whether `LinkInModulesPass` appears in the printed pass pipeline under positive, negative, and last-option-wins combinations. Dependencies are AMDGPU target registration and `-mllvm -print-pipeline-passes`. Integration role: protects pass-manager setup, not IR semantics. Risk: order/precedence of enabling and disabling flags is explicitly part of the test.

## `sources/llvm-project/clang/test/CodeGen/linux-arm-atomic.c`
Purpose: ensures `__atomic_fetch_add` on ARM/Thumb/Linux/FreeBSD lowers to IR `atomicrmw add ... acq_rel`. The only symbol is `exchange_and_add`. Dependencies are ARM triples and C11/GNU atomics lowering. Integration role: basic atomic ABI/IR contract regression. Risk: memory ordering is the key property; target differences should not affect this IR form.

## `sources/llvm-project/clang/test/CodeGen/linux-kernel-struct-union-initializer.c`
Purpose: extensive regression suite for Linux-kernel-style empty/partial initializers on unions/structs with padding, alignment, bitfields, and static storage. Important globals `global_u1`-`global_s6` and functions `test1`-`test16` distinguish local memset/memcpy lowering from static initialization. Dependencies are GNU11, x86_64 layout, and exact IR layout checks including padding bytes and aligned aggregates. Integration role: protects Clang’s aggregate initialization semantics for kernel code patterns where zeroing padding matters. Risk/study note: empty union init `{}` and copying from `const union` are the unusual corners.

## `sources/llvm-project/clang/test/CodeGen/linux-kernel-struct-union-initializer2.c`
Purpose: companion test for non-constant initializers involving unions/structs with internal or trailing padding and bitfields. Functions `test1`-`test6` check explicit stores plus targeted `llvm.memset` only over padding regions. Dependencies are x86_64 GNU11 layout and generated check lines. Integration role: protects non-constant aggregate-init lowering where padding must still be deterministically zeroed. Risk: bitfield packing in `S2` and packed `S5` are especially layout-sensitive.

## `sources/llvm-project/clang/test/CodeGen/loader-replaceable-function.cpp`
Purpose: verifies `-loader-replaceable-function=` marks specified functions with the `loader-replaceable` attribute, including a C++ mangled name. Important symbols are `override_me`, `override_me_cpp`, and control function `dont_override_me`. Dependencies are MSVC x86_64 triple and exact symbol naming. Integration role: option-driven function attribute emission for loader interposition semantics. Risk: matching is by final symbol name, so mangling correctness matters.
