## `sources/llvm-project/clang/test/CodeGen/AArch64/varargs.c`
- Purpose: exhaustive AArch64 varargs codegen regression test for `va_arg`/`va_start`, covering little-endian and big-endian triples. It checks scalar, vector-register, indirect aggregate, HFA, alignment-affected typedef/struct cases, empty records, and the exact `__va_list` field accesses at offsets 0/8/16/24/28.
- Important symbols/integration: global `va_list the_list`; functions like `simple_int`, `aligned_int`, `simple_hfa`, many attribute-driven typedef cases, and `check_start` validating `llvm.va_start`. Main dependencies are `<stdarg.h>`, target ABI lowering, `llvm.ptrmask.p0.i64`, and `FileCheck`; risk is brittleness to deliberate IR refactors because the test encodes exact offset math, stack bumps, BE address adjustments, and when aggregates become indirect or `sret`.

## `sources/llvm-project/clang/test/CodeGen/AArch64/vpcs.c`
- Purpose: validates `aarch64_vector_pcs` calling convention lowering and diagnostics across C, C++, and an unsupported i686 target. It checks both declaration/call sites (`f`, `g`) and definition lowering (`h`).
- Important symbols/integration: `__attribute__((aarch64_vector_pcs))`, mangled C++ names, and `expected-warning` annotations. Risk/study note: this is a small ABI smoke test, so failures usually mean frontend attribute handling or IR calling-convention tagging changed, not target codegen details.

## `sources/llvm-project/clang/test/CodeGen/AMDGPU/amdgpu-atomic-float.c`
- Purpose: verifies Clang emits floating-point `atomicrmw fadd/fsub` for `_Atomic float/double/_Float16` inc/dec forms on AMDGPU and SPIR-V AMD targets, including `-munsafe-fp-atomics` metadata differences.
- Important symbols/integration: functions `test_*_{post,pre}_{inc,dc}`, static `_Atomic` locals, `SAFE/UNSAFE` and `*-SPIRV` prefixes, and metadata `!amdgpu.no.fine.grained.memory`, `!amdgpu.no.remote.memory`, `!amdgpu.ignore.denormal.mode`. Risk: metadata-only changes or legalization changes can break the checks even if semantics stay correct; study the distinction that unsafe mode adds denormal-ignore metadata but does not change the opcode family here.

## `sources/llvm-project/clang/test/CodeGen/AMDGPU/full-bf16.c`
- Purpose: simple bf16 coverage test ensuring `__bf16` arithmetic on many AMDGPU CPUs lowers to LLVM `bfloat` loads/stores and `fdiv`.
- Important symbols/integration: single function `div(__bf16, __bf16)` and many `RUN` lines across `tahiti` through `gfx1250`. Risk is low but targeted: if frontend type lowering or ABI handling for `__bf16` changes, this catches it immediately.

## `sources/llvm-project/clang/test/CodeGen/AMDGPU/nullptr-in-different-address-spaces.cpp`
- Purpose: checks that `nullptr` in ternary expressions with AMDGPU address-space pointers is materialized as a null in the pointee address space, then cast back to generic.
- Important symbols/integration: extern globals `ptr_as3`/`ptr_as5`, functions `get_ptr_as3*` and `get_ptr_as5*`, and IR patterns `addrspacecast (ptr null to ptr addrspace(N))` plus final cast to plain `ptr`. Risk: easy place for incorrect implicit conversions or optimizations to erase address-space-correct nulls.

## `sources/llvm-project/clang/test/CodeGen/AMDGPU/sanitizer.c`
- Purpose: verifies `-fsanitize=function` attaches `!func_sanitize` metadata to normal device functions but not as a kernel-side decoration change; the kernel just calls the sanitized function.
- Important symbols/integration: `function`, `[[clang::device_kernel]] kernel`, and metadata payload `!{i32 -1056584962, i32 1717976574}`. Study note: this is mostly frontend metadata plumbing, not sanitizer runtime behavior.

## `sources/llvm-project/clang/test/CodeGen/ARM/build-attributes.c`
- Purpose: checks ARM build-attribute metadata emission for denormal mode, FP number model, and FP exception behavior under different driver flags.
- Important symbols/integration: only `foo()`, but the real subject is module flags like `"arm-eabi-fp-denormal"`, `"arm-eabi-fp-number-model"`, and `"arm-eabi-fp-exceptions"`. Risk: driver/frontend option mapping changes can silently alter object attributes, so this test protects ABI/toolchain interoperability rather than function IR.

## `sources/llvm-project/clang/test/CodeGen/Atomics.c`
- Purpose: broad frontend lowering test for GCC `__sync_*` builtins and a few `__atomic_fetch_{min,max}` builtins on x86_64 Darwin. It covers arithmetic/bitwise RMWs, fetch-vs-op result forms, CAS, test-and-set/release, fence, and memory-order mapping.
- Important symbols/integration: globals of many integer widths including `__int128`, plus functions `test_op_ignore`, `test_fetch_and_op`, `test_op_and_fetch`, `test_compare_and_swap`, `test_lock`, and `test_atomic`. Risks/study notes: `nand` forms are semantically odd and validated via extra IR ops after `atomicrmw nand`; alignment and return extraction from `cmpxchg` are key ABI details.

## `sources/llvm-project/clang/test/CodeGen/BasicInstrs.c`
- Purpose: minimal “what IR does plain C arithmetic/comparison become” sample file, useful as a baseline rather than a strict regression with `FileCheck`.
- Important symbols/integration: division/remainder functions and boolean comparisons `setlt`/`setgt`; run line emits LLVM IR only. Study note: no assertions means it is better for manual inspection and educational comparison than automated stability guarantees.

## `sources/llvm-project/clang/test/CodeGen/CSKY/csky-abi.c`
- Purpose: CSKY ABI coverage shared by soft-float and hard-float-ABI cases where IR is expected to match. It exercises scalar extension, empty aggregates, register coercions for small/large structs, vector passing, stack-placement edge cases, and varargs lowering.
- Important symbols/integration: many `f_scalar_*`, `f_agg_*`, `f_vec_large_v16i8*`, `f_scalar_stack_*`, and `f_va_*` functions; dependencies are `<stdint.h>`, `<stddef.h>`, `llvm.va_start/end`, and `llvm.memcpy` for aggregate varargs. Risk: this file is dense and ABI-sensitive; seemingly small layout/coercion changes can break many checks, especially around `long double`/`double` handling and by-value aggregate varargs.

## `sources/llvm-project/clang/test/CodeGen/CSKY/csky-hard-abi.c`
- Purpose: validates CSKY hard-float ABI distinctions, especially when floating-point scalars/structs should use FPR-oriented lowering versus integer coercions.
- Important symbols/integration: tests for standalone FP-member structs, mixed FP/integer structs, complex values, flattenable nested arrays/empty structs/unions, register-pressure cases, and stack spill behavior. Study note: the crucial integration role is frontend ABI classification before backend register assignment; the “insufficient FPR/GPR” cases are high-value regression points.

## `sources/llvm-project/clang/test/CodeGen/CSKY/csky-soft-abi.c`
- Purpose: parallel to the hard-ABI file but asserts soft-float ABI behavior, notably that complex FP arguments are coerced into GPR-backed integer aggregates instead of dedicated FPR passing.
- Important symbols/integration: same family of struct/complex/stack tests as the hard-ABI file, with the key changed expectation on `f_doublecomplex`. Risk: because the files are intentionally similar, divergence bugs can hide in only one ABI mode; comparing the complex-number sections is especially useful.

## `sources/llvm-project/clang/test/CodeGen/Inputs/code-coverage-filter1.h`
- Purpose: tiny header input for other code-coverage tests.
- Important symbols/integration: defines `test1(void) {}` only; no local checks. Study note: its role is inclusion/filename filtering, so semantic complexity is intentionally near zero.

## `sources/llvm-project/clang/test/CodeGen/Inputs/code-coverage-filter2.h`
- Purpose: companion tiny header input for code-coverage filtering tests.
- Important symbols/integration: defines `test2(void) {}` only. Risk/study note: any value here is from path identity, not implementation behavior.

## `sources/llvm-project/clang/test/CodeGen/Inputs/sanitizer-extra-source.cpp`
- Purpose: auxiliary translation-unit input for sanitizer multi-source tests.
- Important symbols/integration: single definition `int extra_global;`. Study note: this exists to influence linkage/source-origin behavior elsewhere, not to test codegen in isolation.

## `sources/llvm-project/clang/test/CodeGen/Inputs/sanitizer-ignorelist-vfsoverlay.yaml`
- Purpose: VFS overlay fixture for sanitizer ignorelist tests, modeling one valid virtual file and one broken mapping.
- Important symbols/integration: YAML fields `version`, `roots`, `external-contents`, and placeholders `@DIR@`, `@REAL_FILE@`, `@NONEXISTENT_FILE@`. Risk: parser/overlay tests depend on exact structure and quoting; this is tooling configuration, not C/C++ code.

## `sources/llvm-project/clang/test/CodeGen/Inputs/stdbit.h`
- Purpose: local header shim exposing C23 `stdbit` macros and declarations via Clang builtins for codegen tests without relying on system headers.
- Important symbols/integration: macro wrappers like `stdc_leading_zeros`, `stdc_bit_floor`, `stdc_bit_ceil`, plus typed prototypes across `unsigned char` through `unsigned long long`, and rotate helpers. Study note: this header centralizes builtin naming/typing assumptions; if builtin signatures change, many tests can fail together.

## `sources/llvm-project/clang/test/CodeGen/Inputs/stdio.h`
- Purpose: minimal stdio stub for varargs-related tests needing `vfprintf`/`vprintf` declarations and an inline definition.
- Important symbols/integration: opaque `struct FILE`, `__builtin_va_list`, extern declarations, and a `gnu_inline, always_inline` `vprintf` delegating to `vfprintf`. Risk: intentionally non-realistic implementation (`vfprintf(0, 0, y)`) is fine because only IR/header behavior matters.

## `sources/llvm-project/clang/test/CodeGen/Inputs/update_memprof_inputs.sh`
- Purpose: helper script to regenerate memprof raw input data using a supplied Clang binary.
- Important symbols/integration: `DEFAULT_MEMPROF_FLAGS`, `memprof.cpp` sibling reference, `lld`, `MEMPROF_OPTIONS=log_path=stdout`, and outputs `memprof.exe` plus `memprof.memprofraw`. Risk/study note: this depends on host tool availability and specific profiling flags; it is build-fixture maintenance, not part of normal test execution.

## `sources/llvm-project/clang/test/CodeGen/LoongArch/__fp16-convert.c`
- Purpose: validates scalar conversions between global `__fp16` and `short` on LoongArch via `half -> float -> i16` and inverse `i16 -> float -> half`.
- Important symbols/integration: globals `y`, `z`; functions `bar1` and `bar2`; IR uses `fpext/fptosi` and `sitofp/fptrunc`. Study note: this is a focused frontend type-conversion test, not ABI classification.

## `sources/llvm-project/clang/test/CodeGen/LoongArch/abi-lp64d-empty-structs.c`
- Purpose: checks LoongArch LP64D ABI treatment of empty structs and arrays of empties in C versus C++, especially during flattening for FAR eligibility.
- Important symbols/integration: `empty`, `s1`-`s16`, dual `CHECK-C`/`CHECK-CXX` expectations, and comments documenting observed GCC-compatible but sparsely specified behavior. Risk: high ABI subtlety; the C++ exception for nonzero-length arrays of empty structs is the main study point.

## `sources/llvm-project/clang/test/CodeGen/LoongArch/abi-lp64d-empty-unions.c`
- Purpose: parallel empty-union ABI test for LP64D, again contrasting C and C++ lowering.
- Important symbols/integration: `union u1`, `struct s1`, and expectations that C ignores empty unions while C++ coerces them into integer-sized ABI objects. Study note: small file, but it protects a narrow language-mode-dependent ABI rule.

## `sources/llvm-project/clang/test/CodeGen/LoongArch/abi-lp64d.c`
- Purpose: the main LoongArch LP64D ABI conformance test, covering scalar extension rules, struct/union passing and returns, complex numbers, variadics, and zero-size fields.
- Important symbols/integration: many representative structs/unions (`f16x*`, `f64x*`, mixed FP/int, big by-reference aggregates), `f_va_*` vararg functions, and comments that map directly to ABI clauses. Risk: extremely ABI-sensitive; key study points are unsigned-`int` sign extension, FAR-vs-GAR classification, by-reference thresholds beyond `2*GRLEN`, and how empty/zero-size fields are ignored.

## `sources/llvm-project/clang/test/CodeGen/LoongArch/align.c`
- Purpose: checks default global/string alignment choices on LoongArch32 and LoongArch64.
- Important symbols/integration: globals `s1`-`s4`, `a`-`h`, and `struct H h`; the checks assert explicit `align` values on constants and globals. Study note: this is a simple data-layout smoke test, useful when target datalayout defaults change.

## `sources/llvm-project/clang/test/CodeGen/LoongArch/atomics.c`
- Purpose: validates that C11 atomics of widths 8/32/64 bits are emitted inline on LoongArch32/64, demonstrating `MaxAtomicInlineWidth` coverage.
- Important symbols/integration: `test_i8_atomics`, `test_i32_atomics`, `test_i64_atomics`, `<stdatomic.h>`, and `__c11_atomic_*` builtins lowered to `load atomic`, `store atomic`, and `atomicrmw add`. Risk: narrow but important backend/frontend contract around lock-free width support.

## `sources/llvm-project/clang/test/CodeGen/LoongArch/attributes.cpp`
- Purpose: tests `__attribute__((model(...)))` lowering on LoongArch globals/templates to LLVM `code_model` strings.
- Important symbols/integration: globals `v1`-`v6`, template static `v4<T>`, and mappings `normal -> "small"`, `medium -> "medium"`, `extreme -> "large"`. Study note: this is mostly attribute parsing and IR metadata attachment, including template instantiation behavior.

## `sources/llvm-project/clang/test/CodeGen/LoongArch/bfloat-abi.c`
- Purpose: extensive LoongArch ABI test for `__bf16` in small aggregates on 32-bit and 64-bit targets, showing when results stay scalar/struct-valued, coerce to integer containers, or become `sret`.
- Important symbols/integration: structs `bfloat1`..`bfloat5`, mixed layouts like `floatbfloat*` and `bfloat*float`, functions `h1`..`h5`, `fh*`, `hf`, `h2f`, and target-split `CHECK-LA32/LA64`. Risk/study note: padding/alignment is central; many checks validate loads/stores plus `memcpy`-based coercion, so it is sensitive to layout or ABI threshold changes.

## `sources/llvm-project/clang/test/CodeGen/LoongArch/bfloat-mangle.cpp`
- Purpose: verifies C++ mangling for `__bf16` parameters on LoongArch.
- Important symbols/integration: single function `foo(__bf16)` expected as `_Z3fooDF16b`. Study note: small but important for ABI/link compatibility, distinct from type lowering.

## `sources/llvm-project/clang/test/CodeGen/LoongArch/bitint.c`
- Purpose: checks `_BitInt(N)` size/alignment and ABI passing/return rules on LoongArch32 vs LoongArch64 for widths 7, 65, and 129.
- Important symbols/integration: declarations `pass_BitInt*`, functions `example_BitInt` and `return_large_BitInt*`, `-fexperimental-max-bitint-width=1024`, and target-dependent transitions between direct scalar passing and by-reference temporaries. Risk: `_BitInt` ABI support is subtle and evolving; the width 65 case is especially informative because LA32 and LA64 classify it differently.

## `sources/llvm-project/clang/test/CodeGen/LoongArch/builtin-dbl-approximate.c`
- Purpose: validates approximate double-precision reciprocal and reciprocal-square-root builtins lower to LoongArch LLVM intrinsics when `+d,+frecipe` are enabled.
- Important symbols/integration: `__builtin_loongarch_frecipe_d`, `__builtin_loongarch_frsqrte_d`, aliases `__frecipe_d`/`__frsqrte_d`, and intrinsics `llvm.loongarch.frecipe.d` / `frsqrte.d`. Study note: tight mapping test; failures usually indicate builtin declaration/feature gating issues.

## `sources/llvm-project/clang/test/CodeGen/LoongArch/builtin-flt-approximate.c`
- Purpose: float version of the approximate builtin lowering test.
- Important symbols/integration: `frecipe_s`, `frsqrte_s`, alias spellings, and `llvm.loongarch.frecipe.s` / `frsqrte.s`. Risk/study note: same plumbing as the double file, but for `+f` paths.

## `sources/llvm-project/clang/test/CodeGen/LoongArch/inline-asm-constraints-error.c`
- Purpose: negative test for LoongArch inline-asm immediate constraint validation.
- Important symbols/integration: functions `test_l`, `test_I`, `test_K` and exact diagnostic ranges for constraints `l`, `I`, `K`. Study note: protects frontend constant-range checking before IR generation.

## `sources/llvm-project/clang/test/CodeGen/LoongArch/inline-asm-constraints.c`
- Purpose: positive coverage for LoongArch-specific inline-asm constraints on registers, memory operands, and immediates.
- Important symbols/integration: constraints `f`, `k`, `l`, `m`, `q`, `I`, `J`, `K`, `ZB`, `ZC` across functions `test_*`; IR checks inspect generated asm constraint strings like `"*^ZB"` and `"*m"`. Risk: inline-asm lowering is syntax-sensitive, so even cosmetic normalization can break these tests.

## `sources/llvm-project/clang/test/CodeGen/LoongArch/inline-asm-gcc-regs-error.c`
- Purpose: negative test for invalid GCC register-variable names on LoongArch.
- Important symbols/integration: bad names `$r32`, `$f32`, `$foo` and expected diagnostics. Study note: this covers frontend register-name validation, not inline-asm operand lowering.

## `sources/llvm-project/clang/test/CodeGen/LoongArch/inline-asm-gcc-regs.c`
- Purpose: positive test that numeric and alias GCC register names for GPRs, FPRs, and condition-code registers are accepted and canonicalized.
- Important symbols/integration: register variables using `$r0`/`zero`, `$a0`, `$fp`, `$f0`/`fa0`, `$fcc0`, etc., with `CHECK-COUNT-2` asserting alias pairs map to the same canonical register. Risk/study note: valuable for parser/name-table regressions; the canonicalized register choice in IR is the main contract.

## `sources/llvm-project/clang/test/CodeGen/LoongArch/inline-asm-operand-modifiers.c`
- Purpose: verifies LoongArch operand modifier `%z` handling in inline asm templates.
- Important symbols/integration: `test_z_zero` and `test_z_nonzero`, with asm template `add.w %0, %1, %z2` and constraint `"ri"`. Study note: the interesting part is operand-printing behavior, not arithmetic semantics.

## `sources/llvm-project/clang/test/CodeGen/LoongArch/intrinsic-la32-error.c`
- Purpose: negative and feature-gating tests for LoongArch32 builtins/intrinsics.
- Important symbols/integration: `FEATURE_CHECK` block asserting 64-bit-only builtins reject LA32, plus many range/constness diagnostic tests for `cacop_w`, `dbar`, `ibar`, `break`, `movfcsr2gr`, `movgr2fcsr`, CSR ops, and undeclared `__rdtime_d`. Risk: these tests pin exact diagnostic wording and numeric bounds, so frontend validation changes must be intentional.

## `sources/llvm-project/clang/test/CodeGen/LoongArch/intrinsic-la32.c`
- Purpose: positive lowering test for LA32 builtin/intrinsic support, checking both alias macros and `__builtin_loongarch_*` spellings.
- Important symbols/integration: barriers, syscall/break, CSR/IOCSR/CPUCFG ops, `rdtime*` inline-asm expansions, `movfcsr2gr`, `movgr2fcsr`, `cacop_w`, and exact LLVM intrinsic names. Study note: many functions intentionally discard results; the real contract is correct intrinsic selection plus operand extension/truncation.

## `sources/llvm-project/clang/test/CodeGen/LoongArch/intrinsic-la64-error.c`
- Purpose: LA64 negative test for missing feature requirements and invalid builtin arguments.
- Important symbols/integration: `FEATURE_CHECK` block for 32-bit-only, FPU, and `frecipe`-gated builtins; range/constness checks for `cacop_d`, CSR ops, `lddir_d`, `ldpte_d`, and FCSR builtins. Risk: like the LA32 error file, this is diagnostic-contract heavy.

## `sources/llvm-project/clang/test/CodeGen/LoongArch/intrinsic-la64.c`
- Purpose: positive LA64 lowering coverage for the 64-bit LoongArch builtin surface, including CRC/CRCC, 64-bit CSR/IOCSR ops, assertions, TLB-related ops, and time reads.
- Important symbols/integration: same alias-vs-builtin dual coverage pattern as LA32, plus LA64-only intrinsics `cacop.d`, `crc/crcc *.d.w`, `csrrd/csrwr/csrxchg.d`, `iocsrrd/iocsrwr.d`, `asrtle_d`, `asrtgt_d`, `lddir_d`, `ldpte_d`, and `__rdtime_d()` inline asm. Study note: this file is a direct map from builtin API to LLVM intrinsic namespace; if adding/removing target features, compare it with `intrinsic-la64-error.c` to keep gating and lowering aligned.
