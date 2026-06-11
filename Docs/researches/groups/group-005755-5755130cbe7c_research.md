## `sources/llvm-project/clang/test/CodeGen/builtin-maxnum-minnum.c`
CodeGen/FileCheck regression for `__builtin_elementwise_minnum`/`maxnum` on `_Float16`, `__bf16`, `float`, `double`, and `long double` vector typedefs under `-std=c++20`, `x86_64`, `-disable-llvm-passes -O3`. It verifies direct lowering to `llvm.minnum/maxnum` vector intrinsics plus the special byval ABI for `<2 x x86_fp80>`; the notable risk/study point is that `pfmax80` intentionally calls `__builtin_elementwise_minnum`, so this file also guards against long-double vector semantic mismatches or copy/paste regressions.

## `sources/llvm-project/clang/test/CodeGen/builtin-memfns.c`
C builtin-memory lowering test on `i386-pc-linux-gnu`, covering `__builtin_bzero/memset/memcpy/memmove`, checked fortified variants, `wmemcpy/wmemmove`, and plain libc `memcpy/memccpy`. The important behavior is IR selection and alignment inference: incomplete types fall back safely, packed fields must not overstate alignment, aligned globals preserve higher alignment, and some wide-char paths intentionally stay as library calls rather than `llvm.mem*`.

## `sources/llvm-project/clang/test/CodeGen/builtin-ms-noop.cpp`
MS extensions regression for `__noop` on `x86_64-unknown-unknown` with `-fms-extensions`. It checks that `__noop` evaluates to zero-like expressions without constructing temporaries or running `A::~A`, so the integration role is “parse and erase” rather than runtime codegen; risk is accidental side-effect emission during semantic lowering.

## `sources/llvm-project/clang/test/CodeGen/builtin-nan-exception.c`
Target-agnostic NaN constant-generation test run across AArch64, Lanai, RISC-V, and x86_64. It asserts that signaling/quiet NaN spellings from `__builtin_nan*`/`__builtin_nans*` become the expected IR constants, and that truncating double NaNs to float may quiet them without turning default FP exception behavior into a compile-time failure.

## `sources/llvm-project/clang/test/CodeGen/builtin-nan-legacy.c`
MIPS legacy-NaN mode regression (`-mnan=legacy`) for `__builtin_nan` and `__builtin_nans`. Its main value is documenting the legacy quiet-bit inversion corner case during float truncation, so the test acts as a lock on current APFloat/Clang interaction rather than ideal IEEE semantics.

## `sources/llvm-project/clang/test/CodeGen/builtin-nanf.c`
Constant-folding test for `__builtin_nanf` payload parsing on Darwin. The array `n[]` exercises empty, decimal, and hex payload spellings and uses `grep` on emitted IR to pin exact float NaN payload materialization; study note: this is payload parser coverage, not runtime math behavior.

## `sources/llvm-project/clang/test/CodeGen/builtin-os_log.c`
Large Darwin/x86-only CodeGen test for `__builtin_os_log_format_buffer_size` and `__builtin_os_log_format`. It verifies helper-function synthesis, privacy/mask parsing, width/precision arguments, wide strings, invalid specifiers, `%m`, long double packing, and helper merging; risk is high brittleness because helper names and byte-layout checks are tightly coupled to the emitted ABI encoding.

## `sources/llvm-project/clang/test/CodeGen/builtin-preserve-access-index-typedef.c`
BPF-only debug-info test for `preserve_access_index` applied via `#pragma clang attribute` to typedef’d records/unions. It checks that field access lowers to `llvm.preserve.{struct,union}.access.index` with metadata pointing at the typedef/const-derived `DI` nodes, which matters for BPF CO-RE-style type-preserving relocation.

## `sources/llvm-project/clang/test/CodeGen/builtin-preserve-access-index.c`
General access-index lowering test for arrays, structs, unions, nested aggregates, flexible pointer arithmetic forms, and bitfield-containing layouts. The key symbols are the `unitN` functions and macro `_`; integration-wise it ensures Clang emits preserve intrinsics instead of plain GEPs only for eligible address computations, with debug metadata binding the access path to concrete `DICompositeType`s.

## `sources/llvm-project/clang/test/CodeGen/builtin-recursive.cpp`
Minimal regression for a historical crash/read-past-end involving builtin handling triggered by including `stdio.h` and calling `vprintf(0, 0)`. There is no FileCheck because the purpose is compile stability, so study this as a parser/Sema robustness test rather than IR-shape validation.

## `sources/llvm-project/clang/test/CodeGen/builtin-redeclaration.c`
PR45410 regression for local `extern` redeclarations that conflict with builtin signatures, using `exp`. It ensures such redeclarations are treated as non-builtin and do not inherit builtin call shape or `const`/`-fno-math-errno` attributes, avoiding wrong-code or crashes from mismatched prototypes.

## `sources/llvm-project/clang/test/CodeGen/builtin-rename.c`
Simple name-collision test where user-declared `printf` shadows builtin knowledge. The integration role is symbol-table hygiene: Clang must emit one declaration for `printf` and treat `(const char*)printf` as the user symbol, not duplicate or rename via builtin machinery.

## `sources/llvm-project/clang/test/CodeGen/builtin-rotate.c`
Comprehensive rotate-builtin lowering test for legacy typed builtins, C2Y `__builtin_stdc_rotate_{left,right}`, `_BitInt`, optional `__int128`, and `<stdbit.h>` typed spellings. It pins mapping to `llvm.fshl/fshr`, especially modulo handling of negative or oversized counts and arbitrary-width integers; risk is semantic drift around count normalization and non-power-of-two bit widths.

## `sources/llvm-project/clang/test/CodeGen/builtin-sponentry.c`
Windows ARM/AArch64 test for `__builtin_sponentry`. It only verifies that the builtin lowers to `llvm.sponentry.p0()` and returns a pointer, so its role is ABI-stack-entry exposure rather than arithmetic semantics.

## `sources/llvm-project/clang/test/CodeGen/builtin-sqrt.c`
Two-mode test for `__builtin_sqrtf` on Darwin, split by `-fmath-errno`. It checks the front end chooses libc `sqrtf` when errno semantics matter and `llvm.sqrt.f32` with `memory(none)` when they do not, which is a classic builtin-vs-library lowering boundary.

## `sources/llvm-project/clang/test/CodeGen/builtin-stackaddress.c`
Tiny CodeGen test for `__builtin_stack_address`. It exists to ensure the builtin becomes `llvm.stackaddress.p0()` directly, making it a pure lowering smoke test.

## `sources/llvm-project/clang/test/CodeGen/builtin-stdc-bit-functions.c`
Broad C23 `<stdbit>`/`__builtin_stdc_*` coverage for leading/trailing zero/one counts, first-bit queries, popcount-based queries, bit width/floor/ceil, `_BitInt`, optional `__int128`, and library spellings. The file mainly validates systematic lowering to `llvm.ctlz/cttz/ctpop` plus the extra control flow/select logic for `bit_floor`/`bit_ceil`; risk is off-by-one or zero-input handling across unusual widths and typed wrapper APIs.

## `sources/llvm-project/clang/test/CodeGen/builtin-unpredictable.c`
Optimization-sensitive test for `__builtin_unpredictable` in branches and switches. At `-O1` the builtin must disappear and reappear only as `!unpredictable` metadata, while at `-O0` no metadata should be emitted; the study point is that this builtin is advisory metadata, not a runtime operation.

## `sources/llvm-project/clang/test/CodeGen/builtin-unwind-init.c`
Single-purpose check that `__builtin_unwind_init()` lowers to `llvm.eh.unwind.init()`. This is ABI/exception-plumbing coverage with no extra semantic surface.

## `sources/llvm-project/clang/test/CodeGen/builtin_Float16.c`
Cross-target test for `_Float16` constant-producing builtins: `huge_valf16`, `inff16`, `nanf16`, and `nansf16`. It validates that Clang materializes half-precision infinities and quiet/signaling NaNs consistently on x86 with AVX512FP16, SPIR, ARMv7, and AArch64.

## `sources/llvm-project/clang/test/CodeGen/builtin_clrsb.c`
Regression for `__builtin_clrsb` and `__builtin_clrsbll`. It shows Clang implements count-leading-redundant-sign-bits by sign-testing, conditionally inverting, then using `llvm.ctlz` minus one; risk is signed-width mishandling or missing truncation on the `long long` path.

## `sources/llvm-project/clang/test/CodeGen/builtin_float.c`
Floating builtin comparison test on Windows and big-endian PPC, with special handling for `__fp16`. It ensures `__builtin_is*` comparisons preserve operand precision instead of variadic-promoting everything, and that `__builtin_isinf` uses either native `f16` classification or an `f32`-promoted fallback depending on target support.

## `sources/llvm-project/clang/test/CodeGen/builtin_float_strictfp.c`
Strict-FP counterpart to the previous file, using `#pragma float_control(except, on)` and `-ffp-exception-behavior=maytrap`. The important symbols are constrained `fpext`/`fcmp` intrinsics with `metadata !"fpexcept.strict"`; this guards that per-AST exception mode overrides the command-line default during builtin lowering.

## `sources/llvm-project/clang/test/CodeGen/builtin_set_flt_rounds.c`
Cross-target smoke test for `__builtin_set_flt_rounds`. Its only requirement is correct lowering to `llvm.set.rounding(i32 1)`, so it covers frontend exposure of runtime rounding-mode control.

## `sources/llvm-project/clang/test/CodeGen/builtin_signbit.cpp`
PowerPC endianness-sensitive test for `__builtin_signbit`, `signbitf`, and `signbitl` on `double` and `ppc_fp128 long double`. It inspects the raw integer bit patterns used to extract the sign bit, so its integration role is target-data-layout correctness, with the main risk being endian-specific lane selection for `ppc_fp128`.

## `sources/llvm-project/clang/test/CodeGen/builtin_vectorelements.c`
Test for `__builtin_vectorelements` across fixed-size vectors, ext vectors, ARM NEON, ARM SVE, and RISC-V V. Fixed-width cases constant-fold to literal counts, while scalable vectors lower to `llvm.vscale * factor`; study note: this builtin reports logical element count, which is why x86 SIMD types are explicitly excluded.

## `sources/llvm-project/clang/test/CodeGen/builtins-arm-exclusive.c`
Extensive ARM/AArch64 lowering coverage for exclusive load/store builtins (`ldrex/ldaex/strex/stlex/clrex` plus 64-bit and AArch64 128-bit forms). It verifies type-directed lowering to the right LLVM intrinsics, integer/float/pointer bitcasts, and lo/hi packing for multiword results; risk is ABI-width confusion between ARM32, AArch64, pointers, doubles, and `__int128`.

## `sources/llvm-project/clang/test/CodeGen/builtins-arm-microsoft.c`
ARM ACLE hint builtin test compiled in both Windows/MSVC-compat and EABI modes. It confirms `__yield/__wfe/__wfi/__sev/__sevl` from `<arm_acle.h>` normalize to the same `llvm.arm.hint` opcodes regardless of ABI spelling environment.

## `sources/llvm-project/clang/test/CodeGen/builtins-arm-msvc-compat-error.c`
Negative test for MSVC-only `__emit`. It verifies the builtin requires a constant integer operand under `-fms-extensions`, so the integration role is Sema diagnostics rather than IR generation.

## `sources/llvm-project/clang/test/CodeGen/builtins-arm-msvc-compat-only.c`
Positive/negative pair for `__emit`: accepted on Thumb Windows MSVC mode, rejected as undeclared on plain EABI. The emitted IR is inline asm `.inst.n`, and the truncated constant case documents that only the low 16 bits are used.

## `sources/llvm-project/clang/test/CodeGen/builtins-arm.c`
Large ARM32 builtin coverage file for thread pointer, cache flush, barriers/hints, coprocessor ops, register read/write builtins, prefetch, `vcvtr`, `cls`, and EH return registers. It mainly locks down mapping to the ARM-specific LLVM intrinsic surface and register-string metadata, with risk concentrated in operand packing for `mcrr/mrrc` and stringly-typed system-register accesses.

## `sources/llvm-project/clang/test/CodeGen/builtins-arm64.c`
AArch64 counterpart covering hints/barriers, prefetch/range-prefetch encodings, bit reverse, system register access, `cls`, `jcvt`, `rndr/rndrrs`, and `trap`, across Linux/Windows and `arm64_32`. Important study points are the packed immediate encoding for `range_prefetch_x`, Windows-vs-Linux width differences for `unsigned long`, and target-feature-gated builtins like `rand` and `v8.5a`.

## `sources/llvm-project/clang/test/CodeGen/builtins-array-rank.cpp`
Tiny compile-time test for `__array_rank`. It verifies the builtin constant-folds in ordinary expressions (`__array_rank(int[10]) | 2` -> `3`), so its role is builtin type-trait codegen stability.

## `sources/llvm-project/clang/test/CodeGen/builtins-bitint.c`
C23 `_BitInt` regression for generic bit builtins `__builtin_popcountg`, `ctzg`, and `clzg` at `-O0` and `-O1`. The central invariant is zero-extension of narrow intrinsic results (`i1`, `i2`) back to `i32`, preventing negative/sign-extended answers for sub-byte widths.

## `sources/llvm-project/clang/test/CodeGen/builtins-elementwise-math.c`
Very broad elementwise builtin suite spanning scalar/vector floating math, saturating integer ops, min/max families, bit operations, `_BitInt`, bitfields, address-space globals, and mixed scalar/vector splats. It primarily validates that Clang routes each builtin to the correct LLVM intrinsic or `frem`, preserves odd-width integer semantics, and handles constants/bitfield extraction/scalable vector shuffles correctly; the main risk is brittleness because so many front-end coercion paths and constant-folding cases are encoded in exact IR form.
