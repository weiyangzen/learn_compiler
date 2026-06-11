## `sources/llvm-project/clang/test/CodeGen/X86/vpclmulqdq-builtins.c`
Purpose: CodeGen and constexpr coverage for VPCLMULQDQ intrinsics on 256-bit and AVX512 512-bit vectors. Important symbols/config: `test_mm256_clmulepi64_epi128`, gated `test_mm512_clmulepi64_epi128`, many `TEST_CONSTEXPR` cases over imm8 selectors `0x00/0x01/0x10/0x11`, `+vpclmulqdq`, optional `+avx512f`, C/C++, and experimental constant interpreter runs. Dependencies/integration: `<immintrin.h>` and `builtin_test_helpers.h`; checks lowering to `llvm.x86.pclmulqdq.256/512` and lane-local carryless multiply semantics. Risks/study notes: comments show intentionally removed “all bits set” cases due complexity, so coverage emphasizes representative lane independence and upper-half result behavior rather than exhaustive polynomial identities.

## `sources/llvm-project/clang/test/CodeGen/X86/waitpkg.c`
Purpose: Verify WAITPKG intrinsics map to LLVM X86 intrinsics on both 32/64-bit triples. Important symbols/config: `test_umonitor`, `test_umwait`, `test_tpause`; requires `-target-feature +waitpkg`. Dependencies/integration: `<immintrin.h>`, `stdint.h`, `stddef.h`; checks `_umonitor/_umwait/_tpause` lower to `llvm.x86.umonitor`, `llvm.x86.umwait`, `llvm.x86.tpause`, with 64-bit counters split into 32-bit pieces in IR signatures. Risks/study notes: narrow smoke coverage only; no diagnostic or feature-gating negative cases.

## `sources/llvm-project/clang/test/CodeGen/X86/x86-64-inline-asm.c`
Purpose: Exercise x86_64 inline asm parsing, diagnostics, and numeric-constant emission in backend-visible assembly/IR. Important symbols/config: `f` checks warning/error for scale factor without index; `g` tests `"m"` memory operand with XMM move; `pr40890` tests `"n"` constant constraint on field offsets, large immediates, and `movabsq`. Dependencies/integration: uses `-verify` diagnostics and `FileCheck` against emitted assembly. Risks/study notes: tightly coupled to exact asm pretty-printing and constant formatting; useful for studying how Clang preserves constant expressions in inline asm operands.

## `sources/llvm-project/clang/test/CodeGen/X86/x86-GCC-inline-asm-Y-constraints.c`
Purpose: Check that GCC-style X86 `Y*` asm constraints survive Clang lowering into LLVM IR constraint strings. Important symbols/config: `f_Ym`, `f_Yi`, `f_Yt`, `f_Y2`, `f_Yz`; target CPU `skx`. Dependencies/integration: `<xmmintrin.h>` for vector/MMX types; comments note MC-layer tests cover actual semantics, while this file only validates IR constraint encoding like `=^Yi` and tied operands. Risks/study notes: no execution semantics tested here; value is mainly in front-end constraint translation stability.

## `sources/llvm-project/clang/test/CodeGen/X86/x86-atomic-double.c`
Purpose: Ensure `_Atomic double` increment/decrement expressions become floating `atomicrmw` IR on x86 and x86_64. Important symbols/config: `test_double_post_inc/post_dc/pre_dc/pre_inc`, `pr107054`; generated `CHECK` blocks assert `fadd/fsub` plus post/pre result adjustment. Dependencies/integration: pure C11 atomics, target CPU `core2`; validates frontend expression lowering rather than libatomic calls. Risks/study notes: assumes inline support for 8-byte atomics on both tested ABIs; good reference for pre/post atomic expression value semantics.

## `sources/llvm-project/clang/test/CodeGen/X86/x86-atomic-float.c`
Purpose: Same pattern as the double test, but for `_Atomic float` and one integer control case. Important symbols/config: `test_int_inc`, `test_float_post_inc/post_dc/pre_dc/pre_inc`; checks `atomicrmw add/fadd/fsub` and follow-up scalar ops for pre forms. Dependencies/integration: generated checks from `update_cc_test_checks.py`; same IR expected on i686 and x86_64. Risks/study notes: minimal surface area; useful as baseline that float atomics use direct LLVM floating atomicrmw, not CAS expansion.

## `sources/llvm-project/clang/test/CodeGen/X86/x86-atomic-long_double.c`
Purpose: Validate lowering of `_Atomic long double` operations, which require different strategies on x86_64 versus i686. Important symbols/config: `testinc/testdec/testcompassign/testassign` plus volatile variants and `pr107054`; x86_64 uses `load/store atomic i128` and `cmpxchg` loops, i686 uses `__atomic_load/store/compare_exchange` libcalls around 12-byte `x86_fp80`. Dependencies/integration: heavily ABI-sensitive, checks alignment, memset-padding before bitwise compare, volatile propagation, and expression result semantics. Risks/study notes: this is a key file for frontend ABI lowering of non-native atomic widths; padding/bit-representation handling is fragile and explicitly visible.

## `sources/llvm-project/clang/test/CodeGen/X86/x86-bswap.c`
Purpose: Verify byte-swap builtins lower to generic LLVM `bswap` intrinsics and fold in constexpr evaluation. Important symbols/config: `test__bswapd`, `test_bswap`, `test__bswapq`, `test_bswap64` with `TEST_CONSTEXPR` examples; runs in C/C++ and old/new constant interpreters. Dependencies/integration: `<x86intrin.h>` plus `builtin_test_helpers.h`; checks `llvm.bswap.i32/i64`. Risks/study notes: simple smoke test, but useful because it covers both frontend builtin aliases and compile-time evaluation.

## `sources/llvm-project/clang/test/CodeGen/X86/x86-builtins-vector-width.c`
Purpose: Ensure X86 builtins force or respect function `min-legal-vector-width` attributes. Important symbols/config: typedefs `V2LLi/V4LLi`, functions `foo/goo/hoo`, builtins `__builtin_ia32_undef128/undef256`, explicit `__min_vector_width__` attributes. Dependencies/integration: checks final function attributes `128` vs `256` on i686 target. Risks/study notes: targeted at attribute inference rules rather than codegen of the builtin values themselves.

## `sources/llvm-project/clang/test/CodeGen/X86/x86-builtins.c`
Purpose: Cover scalar bit-cast-style X86 builtins and constexpr folding. Important symbols/config: `_castf32_u32`, `_castf64_u64`, `_castu32_f32`, `_castu64_f64`; `TEST_CONSTEXPR` cases for sign-bit and canonical bit patterns. Dependencies/integration: `<x86intrin.h>`, `builtin_test_helpers.h`; IR checks are plain typed loads, confirming these wrappers are value reinterpretations instead of target intrinsics. Risks/study notes: good example that some “x86 builtins” are frontend header shims with generic lowering.

## `sources/llvm-project/clang/test/CodeGen/X86/x86-cf-protection.c`
Purpose: Verify `-fcf-protection` affects predefined macros, target validation, and emitted module metadata. Important symbols/config: preprocess checks for `__CET__` values `1/2/3`, negative check for unsupported CPU, IR metadata checks `cf-protection-return/branch`. Dependencies/integration: trivial `foo` exists only to force IR emission; spans preprocessor and CodeGen layers. Risks/study notes: no per-function behavior tested, only TU-level feature plumbing.

## `sources/llvm-project/clang/test/CodeGen/X86/x86-crc-builtins.c`
Purpose: Ensure CRC32 intrinsics map to the correct SSE4.2/X86 LLVM intrinsics across 32/64-bit forms. Important symbols/config: `__crc32b/w/d/q` and `_mm_crc32_u8/u16/u32/u64`; gated 64-bit cases under `__x86_64__`; features `+sse4.2` or `+crc32`. Dependencies/integration: `<x86intrin.h>`; checks `llvm.x86.sse42.crc32.*`. Risks/study notes: alias coverage is strong, but there are no constexpr or negative-feature tests.

## `sources/llvm-project/clang/test/CodeGen/X86/x86-enqcmd-builtins.c`
Purpose: Verify ENQCMD intrinsics lower correctly and boolean-like i8 results are zero-extended to C `int`. Important symbols/config: `test_enqcmd`, `test_enqcmds`; `-target-feature +enqcmd`. Dependencies/integration: `<immintrin.h>`; checks calls to `llvm.x86.enqcmd` and `llvm.x86.enqcmds`. Risks/study notes: focuses on return type adaptation, which is the main frontend concern here.

## `sources/llvm-project/clang/test/CodeGen/X86/x86-inline-asm-min-vector-width.c`
Purpose: Infer `min-legal-vector-width` from inline asm vector operands/results. Important symbols/config: custom `__m128i/__m256i/__m512i`, functions `testXMMout/YMMout/ZMMout` and input variants using `"v"` constraints with `vmovdqu/vmovdqu64`. Dependencies/integration: emitted function attributes must track widest asm vector touched: `128/256/512`. Risks/study notes: useful for understanding that inline asm participates in vector-width legalization requirements just like builtins and signatures.

## `sources/llvm-project/clang/test/CodeGen/X86/x86-intrinsics-imm.c`
Purpose: Diagnostic test that many X86 intrinsics and builtins require constant immediate operands. Important symbols/config: dozens of `check_*` wrappers, each expecting `must be a constant integer` or similar errors, with features enabled for f16c/avx/sse4a/aes/xop/avx2/tbm. Dependencies/integration: `<x86intrin.h>` with `__MM_MALLOC_H` suppressed; uses `-verify` only, no IR. Risks/study notes: broad but shallow; valuable index of immediate-constrained APIs and the exact builtin names producing diagnostics.

## `sources/llvm-project/clang/test/CodeGen/X86/x86-long-double.cpp`
Purpose: Check target/flag-dependent representation and ABI of `long double` on x86/x86_64. Important symbols/config: global `x`, `size = sizeof(x)`, function `foo`; matrix covers default fp80, `-mlong-double-64`, `-mlong-double-128`, and `-malign-double`. Dependencies/integration: checks both storage type/alignment and mangled C++ function signatures (`double`, `x86_fp80`, `fp128`). Risks/study notes: concise ABI reference; alignment and size vary by triple and mode.

## `sources/llvm-project/clang/test/CodeGen/X86/x86-nontemporal.c`
Purpose: Validate non-temporal load/store intrinsics generate aligned loads/stores with `!nontemporal` metadata, even when `-fmax-type-align=16` would otherwise cap alignment on Darwin. Important symbols/config: stream load/store tests for 128/256/512-bit scalar and integer vectors. Dependencies/integration: `<immintrin.h>`, features through AVX512F; checks explicit alignment `16/32/64`. Risks/study notes: comments tie this to PR33830; emphasis is alignment correctness, not instruction selection.

## `sources/llvm-project/clang/test/CodeGen/X86/x86-serialize-intrin.c`
Purpose: Smoke test for `_serialize()` builtin lowering. Important symbols/config: single `test_serialize`, feature `+serialize`. Dependencies/integration: `<immintrin.h>`; checks `llvm.x86.serialize()`. Risks/study notes: minimal plumbing test only.

## `sources/llvm-project/clang/test/CodeGen/X86/x86-soft-float.c`
Purpose: Check how soft-float ABI changes i386 parameter passing under `-mregparm 3`. Important symbols/config: `f1(float)`; hard-float expects plain `float`, soft-float expects `float inreg`. Dependencies/integration: single signature-level ABI test. Risks/study notes: tiny but useful distinction between register calling convention and FP ABI lowering.

## `sources/llvm-project/clang/test/CodeGen/X86/x86-ssc-mark.c`
Purpose: Verify `__SSC_MARK` expands to the expected inline-asm byte sequence and preserves `ebx/rbx`. Important symbols/config: `ssc_mark`, X86/X64 assembly checks, explicit save/restore of base pointer register before `.byte 100,103,144`. Dependencies/integration: `<immintrin.h>`; backend asm emission only. Risks/study notes: sensitive to exact register choices and calling-convention constraints, especially EBX use on 32-bit.

## `sources/llvm-project/clang/test/CodeGen/X86/x86-tsxldtrk-builtins.c`
Purpose: Smoke coverage for TSX load-address-tracking intrinsics. Important symbols/config: `test_xsusldtrk`, `test_xresldtrk`, feature `+tsxldtrk`. Dependencies/integration: `<immintrin.h>`; lowers to `llvm.x86.xsusldtrk` and `llvm.x86.xresldtrk`. Risks/study notes: pure intrinsic-plumbing test.

## `sources/llvm-project/clang/test/CodeGen/X86/x86-uintr-builtins.c`
Purpose: Verify user-interrupt intrinsics map to the right LLVM intrinsics and preserve return typing. Important symbols/config: `_clui`, `_stui`, `_testui`, `_senduipi`; feature `+uintr`. Dependencies/integration: `<x86gprintrin.h>`; checks void/i8/i64 operand forms. Risks/study notes: only 64-bit tested, matching feature availability assumptions in this file.

## `sources/llvm-project/clang/test/CodeGen/X86/x86-vec-i128.c`
Purpose: ABI regression matrix for vectors whose element type is `__int128`, across targets, feature levels, and `-fclang-abi-compat=9`. Important symbols/config: `v16u64/v16u128`, `v32u64/v32u128`, `v64u64/v64u128`; functions `test_v16u128/test_v32u128/test_v64u128`. Dependencies/integration: checks whether parameters are register values or `byval`, and required alignments `16/32/64` varying by OS and AVX/AVX512 support. Risks/study notes: dense ABI reference; especially valuable for observing historical Clang ABI compatibility behavior.

## `sources/llvm-project/clang/test/CodeGen/X86/x86-vec-struct-packing.c`
Purpose: Compare packed struct layout containing intrinsic vector types on Windows vs non-Windows ABIs. Important symbols/config: `#pragma pack(1)`, structs around `__m64/__m128/__m256/__m512` variants, compile-time size checks via negative arrays, record-layout dumps. Dependencies/integration: `<x86intrin.h>`; Windows keeps natural vector alignment and pads heavily, Darwin packed layout collapses alignment to 1. Risks/study notes: direct evidence that MS layout rules trump pack(1) for these vector members.

## `sources/llvm-project/clang/test/CodeGen/X86/x86-vector-width.c`
Purpose: Infer function `min-legal-vector-width` from return types, argument types, and calls involving 128/256-bit vector types. Important symbols/config: `foo/goo/hoo/joo/koo/loo/moo/noo`, prototypes `ret_128/ret_256/arg_128/arg_256`. Dependencies/integration: plain i686 CodeGen; checks attribute propagation without any X86 builtin usage. Risks/study notes: complements builtin/asm vector-width tests by showing type-driven inference alone.

## `sources/llvm-project/clang/test/CodeGen/X86/x86.c`
Purpose: Ensure named x86 asm constraints map to expected register names in emitted IR/asm metadata. Important symbols/config: `test1` uses `"=a"`, `"=b"` outputs and `"c"`, `"d"`, `"S"`, `"D"`, `"t"`, `"u"` inputs. Dependencies/integration: RUN lines grep emitted IR for register strings `ax/bx/cx/dx/di/si/st/st(1)`. Risks/study notes: very old-school smoke test, but useful for register-name mapping coverage.

## `sources/llvm-project/clang/test/CodeGen/X86/x86_32-arguments-darwin.c`
Purpose: Large ABI conformance suite for i386 Darwin argument passing, returning, varargs, vectors, structs/unions, bitfields, blocks, and alignment edge cases. Important symbols/config: dozens of `f0`-`f67` cases covering scalars, small/large structs, vector wrappers, `sret`, `byval`, enums, block pointers, aligned/packed records, varargs extraction, and special cases like zero-width bitfields. Dependencies/integration: target `i386-apple-darwin9`, `-fblocks`; checks LLVM signature shapes rather than code bodies. Risks/study notes: this is a dense ABI oracle; comments explicitly record known Clang misalignment quirks on i386 for some byval cases.

## `sources/llvm-project/clang/test/CodeGen/X86/x86_32-arguments-iamcu.c`
Purpose: ABI signature coverage for Intel MCU i386 variant with soft-float. Important symbols/config: scalar functions, small/padded/large struct passing/return, varargs, and `long double` treated as `double`. Dependencies/integration: target `i386-pc-elfiamcu -mfloat-abi soft`; checks coercions like `i24`, `i64`, `sret`, and byval placement. Risks/study notes: demonstrates IAMCU-specific simplifications, especially `long double` ABI.

## `sources/llvm-project/clang/test/CodeGen/X86/x86_32-arguments-linux.c`
Purpose: Linux i386 counterpart to the mixed vector/byval varargs ABI case. Important symbols/config: `f56` and helper `f56_0`, vector typedef matrix from 8 to 32 bytes. Dependencies/integration: checks that vector arguments and struct wrappers are passed with Linux-specific alignments, notably `<1 x double>` and `<2 x double>` register forms with byval wrappers aligned to 4. Risks/study notes: narrow slice, but useful contrast with Darwin’s 16-byte alignments for similar cases.

## `sources/llvm-project/clang/test/CodeGen/X86/x86_32-arguments-nommx.c`
Purpose: Show that disabling MMX changes 64-bit vector ABI, while SSE2 vectors still use SSE registers. Important symbols/config: `i32v2` in `a`, `i32v4` in `b`; features `-mmx +sse2`. Dependencies/integration: signature checks only: 8-byte vector coerced to `i64`, 16-byte vector remains `<4 x i32>`. Risks/study notes: focused ABI guard for feature-dependent vector classification.

## `sources/llvm-project/clang/test/CodeGen/X86/x86_32-arguments-realign.c`
Purpose: Verify byval realignment when an i386 Darwin struct contains `long double`. Important symbols/config: `struct s0 { long double a; }`, `f0`, external `f0_g0`. Dependencies/integration: checks memcpy from byval align 4 source into align 16 local before use. Risks/study notes: captures frontend compensation for caller/callee stack alignment mismatch.

## `sources/llvm-project/clang/test/CodeGen/X86/x86_32-arguments-win32.c`
Purpose: Broad Win32 i386 ABI test covering small struct returns, vector argument passing, `fastcall`, alignment-sensitive records, and variadic behavior. Important symbols/config: early `f1_*`-`f6_*` scalar/struct cases; vector receivers `receive_vec_*`; underaligned record and aligned variadic cases; `__declspec(align)` and `__fastcall`. Dependencies/integration: checks MSVC-compatible rules such as first three vectors in registers, oversized vectors indirect, and aligned fixed variadic args passed indirectly. Risks/study notes: especially useful for understanding divergence from SysV i386 and the “bug-for-bug” commentary Clang intentionally does not follow.

## `sources/llvm-project/clang/test/CodeGen/X86/x86_32-fpcc-struct-return.c`
Purpose: Compare `-fpcc-struct-return` vs `-freg-struct-return` across Darwin/Linux/Win32 i386. Important symbols/config: `Big`, `Small`, `Short`, `ZeroSized`, functions `returnBig/Small/Short/Zero`. Dependencies/integration: checks whether small structs return directly as integers or via hidden sret/void form depending on option/default. Risks/study notes: compact reference for historical i386 struct-return ABI switches.

## `sources/llvm-project/clang/test/CodeGen/X86/x86_32-inline-asm.c`
Purpose: Diagnose size mismatches for 32-bit X86 inline asm constraints, including feature-sensitive `"x"` vector constraints. Important symbols/config: `func1`, `_func2/_func3/_func4` with per-function `__target__` attributes, 64-bit scalar `val`, vector globals `val128/256/512`. Dependencies/integration: `-verify` only; checks invalid input/output size diagnostics for classic register constraints and AVX/AVX512 gating for `"x"`. Risks/study notes: good map of constraint width limits and how per-function target features override TU defaults.

## `sources/llvm-project/clang/test/CodeGen/X86/x86_32-xsave.c`
Purpose: Verify i386 lowering of XSAVE/XRSTOR/XGETBV/XSETBV-family builtins and header intrinsics. Important symbols/config: macro-selected blocks `TEST_XSAVE/XGETBV/XSETBV/XSAVEOPT/XSAVEC/XSAVES`, local `tmp_ULLi/tmp_Ui/tmp_vp`; high/low 32-bit splitting of 64-bit state masks. Dependencies/integration: `<x86intrin.h>` with `__MM_MALLOC_H`; checks calls to corresponding `llvm.x86.*` intrinsics and wrapper aliases. Risks/study notes: coverage is broad across variants, but centered on argument marshalling rather than state-buffer layout semantics.

## `sources/llvm-project/clang/test/CodeGen/X86/x86_64-PR42672.c`
Purpose: Regression tests around inline asm output constraints writing into aggregates or odd-sized objects. Important symbols/config: `_raw_spin_lock`, `unusual_struct`, optional failure cases `odd_struct/big_struct/x_constraint_nofit/crbug_999160_*`, success case `x_constraint_fit`. Dependencies/integration: checks IR for output-only asm results stored into allocas, and exact diagnostics like “impossible constraint” or “invalid output size for constraint”. Risks/study notes: key study point is that Clang must not treat output-only vars as inputs and must reject non-coercible register outputs.

## `sources/llvm-project/clang/test/CodeGen/X86/x86_64-arguments-darwin.c`
Purpose: Regression for passing a struct with anonymous union containing `long double` on x86_64 Darwin. Important symbols/config: `str`, `func`, global `ss`, `f9122143`. Dependencies/integration: single check that `func` declaration uses `(i64, double)`, reflecting Darwin ABI classification of this aggregate. Risks/study notes: tiny but very ABI-specific.

## `sources/llvm-project/clang/test/CodeGen/X86/x86_64-arguments-win32.c`
Purpose: Verify x64 Windows ABI signature details for small integer extensions and complex types. Important symbols/config: `f1`-`f4` small integer args without sign/zero extension, `_Complex float/double` in `f5`-`f8`. Dependencies/integration: checks direct `i8/i16` parameters, `_Complex float` coerced to `i64`, `_Complex double` indirect or sret. Risks/study notes: useful because Win64 differs from SysV in both extension and complex handling.

## `sources/llvm-project/clang/test/CodeGen/X86/x86_64-arguments.c`
Purpose: Comprehensive SysV x86_64 ABI suite covering scalar, aggregate, vector, varargs, AVX/AVX512 transitions, `__int128`, `_BitInt(128)`, and debug info for `__va_list_tag`. Important symbols/config: numerous `f0`-`f74` tests, AVX/AVX512-specific declarations, varargs helpers `test49`-`test64`, aggregate/vector wrappers, `f65/f66` edge cases. Dependencies/integration: uses `stdarg.h`, multiple target-feature runs; checks signature coercions, byval alignments, va_arg register-save logic, and feature-dependent passing of `__m256/__m512` aggregates. Risks/study notes: one of the densest ABI references in this subset; comments capture intentional policy such as always passing some large vectors in memory for varargs stability.

## `sources/llvm-project/clang/test/CodeGen/X86/x86_64-atomic-128.c`
Purpose: Ensure 16-byte atomic operations inline on x86_64 rather than becoming libcalls in IR. Important symbols/config: `test_sync_call`, `test_c11_call`, `test_atomic_call`, `test_expression`; uses `__sync_*`, `__c11_atomic_*`, `__atomic_*`, and compound assignment syntax. Dependencies/integration: checks `atomicrmw add/sub/or/and` with align 16. Risks/study notes: backend may later legalize depending on `cmpxchg16b`, but frontend IR should stay inline.

## `sources/llvm-project/clang/test/CodeGen/X86/x86_64-floatvectors.c`
Purpose: Regression tests for `__builtin_va_arg` on small float/double vector-like structs so in-register extraction does not exceed alloca size and get SROA’d away incorrectly. Important symbols/config: `vec3f`, `vec4f`, `vec2d`, mixed float/double structs, functions `Vec3FTest` through `Vec1D1FTest`. Dependencies/integration: checks register-branch copies into exact temporary aggregate layouts using GEPs into synthetic `{ <2 x float>, ... }` structs. Risks/study notes: very targeted to va_arg lowering correctness and optimizer interaction.

## `sources/llvm-project/clang/test/CodeGen/X86/x86_64-instrument-functions.c`
Purpose: Verify `-finstrument-functions` and `-finstrument-functions-after-inlining` attach the correct LLVM function attributes. Important symbols/config: `always_inline` `leaf`, caller `root`; checks normal attributes versus `instrument-function-entry-inlined/exit-inlined`. Dependencies/integration: `-disable-llvm-passes` isolates frontend attributes from optimization effects. Risks/study notes: no call insertion is checked here, only attribute tagging.

## `sources/llvm-project/clang/test/CodeGen/X86/x86_64-longdouble.c`
Purpose: Compare `long double` and `long double _Complex` ABI/varargs behavior on Android x86_64 (`fp128`) versus GNU x86_64 (`x86_fp80`). Important symbols/config: globals `dataLD/dataLDC`, `TestLD/TestLDC`, `TestGetVar*`, `TestPassVar*`. Dependencies/integration: checks storage types, function signatures, vararg passing/extraction branches, and complex aggregate passing. Risks/study notes: concise cross-target ABI study; especially useful for understanding that Android promotes x86_64 long double to IEEE quad.

## `sources/llvm-project/clang/test/CodeGen/X86/x86_64-mno-sse.c`
Purpose: Diagnostic guard that disabling SSE on x86_64 makes double return/use ABI-invalid. Important symbols/config: `f1`, `f2`, commented `pass_double`. Dependencies/integration: `-verify` with `-target-feature -sse -target-feature -sse2`; requires x86 registered target. Risks/study notes: documents frontend hard error rather than fallback lowering.

## `sources/llvm-project/clang/test/CodeGen/X86/x86_64-mno-sse2.c`
Purpose: Same as above but specifically for SSE2-disabled x86_64. Important symbols/config: `f1`, `f2`, `call_double`; expected errors on return and call use of `double`. Dependencies/integration: `-verify`, registered target. Risks/study notes: highlights that x86_64 baseline ABI fundamentally assumes SSE2.

## `sources/llvm-project/clang/test/CodeGen/X86/x86_64-profiling-keep-fp.c`
Purpose: Check profiling (`-pg`) preserves a frame pointer on x86_64 even at `-O3`. Important symbols/config: trivial `main`; RUN lines vary `-mframe-pointer=non-leaf/all`. Dependencies/integration: assembly-level check for `pushq %rbp`. Risks/study notes: tiny code, but important backend policy test for profiling compatibility.

## `sources/llvm-project/clang/test/CodeGen/X86/x86_64-vaarg.c`
Purpose: Regression coverage for va_arg handling of empty records and records with ignored empty members on x86_64. Important symbols/config: `empty_record_test`, struct `s1`, function `f`; checks `__va_list_tag` offsets, register-vs-memory branching, and memcpy/coercion. Dependencies/integration: generated `CHECK` assertions inspect full frontend va_arg lowering. Risks/study notes: shows how empty members disappear from ABI while still affecting source-level types.

## `sources/llvm-project/clang/test/CodeGen/X86/x86_64-xsave.c`
Purpose: 64-bit counterpart to the XSAVE test, including both legacy and `64` suffixed builtins/intrinsics. Important symbols/config: same macro-selected families as i386 test, plus `_xsave64/_xrstor64/_xsaveopt64/_xsavec64/_xsaves64/_xrstors64`. Dependencies/integration: `<x86intrin.h>`; checks 64-bit pointer alignment and mask splitting into high/low i32 pieces. Risks/study notes: broader than i386 because it distinguishes `xsave` vs `xsave64` intrinsic names.

## `sources/llvm-project/clang/test/CodeGen/X86/x86_inlineasm_curly_bracket_escape.c`
Purpose: Ensure extended inline asm correctly escapes literal AVX512 curly-brace syntax for masks/zeroing. Important symbols/config: `test_curly_brackets` with asm string `%{%%k1%}%{z%}`. Dependencies/integration: target CPU `skylake-avx512`; `FileCheck` expects final asm text `%xmm1,%xmm0,%xmm1 {%k1}{z}`. Risks/study notes: parser/pretty-printer regression test, not semantic codegen.

## `sources/llvm-project/clang/test/CodeGen/X86/xop-builtins-cmp.c`
Purpose: Verify XOP comparison intrinsics lower to vector compares plus sign-extension masks, or to constant all-zero/all-ones results for FALSE/TRUE forms. Important symbols/config: exhaustive families `_mm_comlt/comle/comgt/comge/comeq/comneq/comfalse/comtrue_*` over signed/unsigned element widths. Dependencies/integration: `<x86intrin.h>` with `+xop`; checks generic LLVM `icmp`/`sext` patterns rather than target intrinsics for many compare forms. Risks/study notes: broad semantic matrix; good reference for which XOP compare intrinsics are pure frontend compositions.

## `sources/llvm-project/clang/test/CodeGen/X86/xop-builtins.c`
Purpose: Large XOP intrinsic lowering and constexpr suite covering multiply-accumulate, horizontal add/sub, conditional move, permutations, rotates/shifts, compare wrappers, and fractional extract ops. Important symbols/config: many `test_mm_*`/`test_mm256_*` functions; `TEST_CONSTEXPR` validates several compositional intrinsics like `_mm_cmov_si128`, rotate immediates, and variable rotates. Dependencies/integration: `<x86intrin.h>` and `builtin_test_helpers.h`; checks both direct `llvm.x86.xop.*` intrinsics and generic IR patterns like `llvm.fshl` or `and/or/xor`. Risks/study notes: strong breadth, but not full parameter-space coverage; comments tie some behavior to LLVM fast-isel tests, making this useful as front-end counterpart.

## `sources/llvm-project/clang/test/CodeGen/_Bool-conversion.c`
Purpose: Verify pointer/function-pointer-to-`_Bool` conversions optimize correctly in IR. Important symbols/config: `f0_0`, `f0`, `f1`; one case uses statement-expression and null function pointer. Dependencies/integration: i386 `-O2`; `f0` should constant-fold to `ret i32 1`. Risks/study notes: small generic CodeGen test, not X86-specific despite directory context.

## `sources/llvm-project/clang/test/CodeGen/aapcs-align.cpp`
Purpose: AAPCS32 ABI test for alignment-driven aggregate passing, including packed/over-aligned structs and oversized bitfields. Important symbols/config: `S`, `S8`, `S16`, `SF8`, `SF16`, `P`, `P8`, `OverSizedBitfield`, `VeryOverSizedBitfield`, globals recording `sizeof/alignof`, and call sites `g0`-`g8`. Dependencies/integration: ARM target `cortex-a8`; checks whether structs are lowered as arrays of ints/i64 or indirect byval, with natural alignment capped at 8. Risks/study notes: strong study file for how AAPCS32 uses containerized array types to encode aligned aggregates in IR.

## `sources/llvm-project/clang/test/CodeGen/aapcs-bitfield-access-unit.c`
Purpose: Dump-record-layout regression for AAPCS bitfield storage-unit decisions, with and without `-faapcs-bitfield-width`. Important symbols/config: structs `st0`-`st19`, including volatile, packed, zero-width bitfields, and mixed underlying types; checks `CGBitFieldInfo` storage size/offset. Dependencies/integration: ARM/Thumb big- and little-endian triples, `-fdump-record-layouts-simple`; only layout metadata is examined. Risks/study notes: valuable for frontend ABI layout rules, especially how declared type, volatility, packing, and zero-width fields change storage unit selection.
