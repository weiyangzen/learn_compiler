## `sources/llvm-project/clang/test/CodeGen/X86/avx512fp16-abi.c`
Purpose: ABI classification regression test for `_Float16` aggregates on `x86_64-linux` with `+avx512fp16`, run in both C and C++ modes.

Important symbols/configuration:
- `half1`..`half5`, `floathalf*`, `halffloat`, `half2float`: probe how small half-only and mixed float/half structs are returned.
- `pr51813`, `pr51813_2`, `sf2`, `fs2`: exercise empty-struct members inside aggregates.
- `pr52011*`: check return ABI for aggregates mixing `float`/`double`/`_Float16` and empty members.
- `RUN` lines compare emitted LLVM IR with `FileCheck` for both C and C++.

Dependencies:
- Clang `_Float16` support and x86 ABI lowering.
- No external headers; this is pure frontend ABI coverage.

Integration role:
- Verifies how Clang classifies small aggregates into scalar/vector IR types such as `half`, `<2 x half>`, `<4 x half>`, `{ <4 x half>, half }`, `{ float, double }`, or `sret`.
- Explicitly captures C vs C++ differences when empty structs participate in layout/classification.

Risks:
- Very sensitive to ABI-classifier changes and empty-struct language semantics.
- The C/C++ divergence cases are easy to break because the same source layout is expected to lower differently.

Study notes:
- The visible pattern is: 1 half -> `half`, 2 halves -> `<2 x half>`, 3-4 halves -> `<4 x half>`, 5 halves -> split aggregate.
- Mixed `float` + `_Float16` cases are still expected to be packed into compact IR return forms.
- Empty struct members are the interesting edge case: C often stays vector-like, while C++ checks show different lowering and, in one case, `sret`.

## `sources/llvm-project/clang/test/CodeGen/X86/avx512fp16-builtins-constrained-cmp.c`
Purpose: strict-FP codegen test for AVX512-FP16 compare-mask intrinsics.

Important symbols/configuration:
- Built with `-ffp-exception-behavior=strict`, `-ffreestanding`, `-flax-vector-conversions=none`, `+avx512fp16`, `+avx512vl`.
- Covers `_mm_cmp_ph_mask`, `_mm256_cmp_ph_mask`, `_mm512_cmp_round_ph_mask`, and masked variants.
- Enumerates comparison immediates across the full predicate space (`0`..`31`) and checks the exact intrinsic operand encoding.

Dependencies:
- `<immintrin.h>` for AVX512-FP16 intrinsics.
- LLVM target intrinsics `llvm.x86.avx512fp16.mask.cmp.ph.{128,256,512}`.

Integration role:
- Ensures Clang lowers compare builtins directly to target intrinsics with the right lane width, mask width, predicate immediate, and optional rounding immediate.
- Confirms masked and unmasked forms preserve the same predicate encoding.

Risks:
- Highly repetitive; omissions or copy/paste mistakes are easy to miss.
- The test is tightly coupled to exact intrinsic names and immediate numbering.

Study notes:
- 128-bit compares map to `<8 x half>`/`__mmask8`, 256-bit to `<16 x half>`/`__mmask16`, 512-bit to `<32 x half>`/`__mmask32`.
- Rounded 512-bit compare forms add the final rounding immediate (`i32 8` for `_MM_FROUND_NO_EXC` in these checks).
- This file validates target-intrinsic lowering, not generic `fcmp` formation.

## `sources/llvm-project/clang/test/CodeGen/X86/avx512fp16-builtins-constrained.c`
Purpose: verify that FP16 sqrt builtins use constrained LLVM intrinsics under strict exception semantics, while still producing the same assembly.

Important symbols/configuration:
- `STRICT` plus `#pragma float_control(except, on)` is used to override the global floating-point mode.
- `RUN` lines test C and C++, LLVM IR and assembly, with and without `-ffp-exception-behavior=maytrap`.
- Functions covered: `_mm_sqrt_sh`, `_mm_mask_sqrt_sh`, `_mm_maskz_sqrt_sh`, `_mm512_sqrt_ph`, `_mm512_mask_sqrt_ph`, `_mm512_maskz_sqrt_ph`.

Dependencies:
- `<immintrin.h>`.
- Generic LLVM sqrt intrinsics and `llvm.experimental.constrained.sqrt.*`.
- x86 assembly checks for `vsqrtsh` / `vsqrtph`.

Integration role:
- Proves the frontend threads FP exception behavior into builtin lowering.
- Confirms masked scalar/vector wrappers are built around the constrained/unconstrained sqrt result without changing final instruction selection.

Risks:
- The test is IR-shape-sensitive and depends on exact intrinsic selection.
- Visible issue: comments use `COMMONIR` prefixes, but the `RUN` lines only request `COMMON`, `UNCONSTRAINED`, `CONSTRAINED`, and `CHECK-ASM`. As written, the `COMMONIR` checks appear inactive.

Study notes:
- Unconstrained mode expects `llvm.sqrt.*`; strict mode expects `llvm.experimental.constrained.sqrt.*`.
- Scalar `_sh` forms operate on lane 0 and reconstruct the vector.
- Masked vector forms are expressed as `bitcast mask -> <N x i1>` plus `select`.

## `sources/llvm-project/clang/test/CodeGen/X86/avx512fp16-builtins.c`
Purpose: the main AVX512-FP16 builtin lowering regression suite, spanning constexpr folding, generic IR formation, target intrinsic selection, masking behavior, conversions, loads/stores, comparisons, reductions, and complex-half operations.

Important symbols/configuration:
- `RUN` lines cover C/C++, x86_64 and i686, plus `-fexperimental-new-constant-interpreter`.
- Uses `<immintrin.h>` and `builtin_test_helpers.h`.
- `TEST_CONSTEXPR(...)` checks constant folding for many constructors, casts, arithmetic cases, and special values.
- Function groups visibly cover:
  - constructors/casts/zero/undefined helpers,
  - scalar `_sh` lane-0 ops,
  - vector arithmetic/min/max/abs/conj,
  - compare-mask builtins,
  - load/store/move helpers,
  - reciprocal/sqrt/getexp/getmant/scalef/reduce/roundscale,
  - huge conversion surface between half/float/double/int/uint widths,
  - fused multiply-add/sub variants,
  - complex scalar and packed-half complex intrinsics,
  - reductions and permutation/blend helpers,
  - alias intrinsics that should lower identically to primary names.

Dependencies:
- AVX512-FP16 target support in Clang/LLVM.
- LLVM generic ops (`fadd`, `sitofp`, `fcmp`, `llvm.fma.*`, reductions, shuffles, masked load/store).
- Many x86 target intrinsics such as `llvm.x86.avx512fp16.*`, plus AVX512 conversion helpers.

Integration role:
- This is effectively the frontend contract for AVX512-FP16 builtin lowering.
- It validates which builtins become plain LLVM IR, which require x86-specific intrinsics, how masks are represented, and which operations are constexpr-foldable.

Risks:
- Extremely large and monolithic; failures can be hard to isolate and updates can be noisy.
- Many checks depend on exact IR spelling (`bitcast`, `freeze`, `select`, specific intrinsic names), so harmless IR canonicalization can break the file.
- Copy/paste surface is large, especially in the repeated mask/round/maskz/mask3 families.

Study notes:
- Broad lowering pattern:
  - simple vector math often becomes generic LLVM IR (`fadd`, `fsub`, `fmul`, `fdiv`, `fcmp`);
  - explicit rounding, transcendental helpers, many conversions, and FP16-specific ops become `llvm.x86.avx512fp16.*`;
  - scalar `_sh` intrinsics usually `extractelement` lane 0, operate on `half`, then `insertelement` back;
  - mask forms commonly `bitcast` scalar mask integers to `<N x i1>` and use `select`;
  - packed complex-half helpers often bitcast through `<4 x float>` or `<16 x float>` and call dedicated complex intrinsics.
- The constexpr checks are as important as the IR checks: they assert frontend semantic folding, not just backend lowering.
- `__x86_64__` guards isolate 64-bit scalar conversion coverage from 32-bit builds.

## `sources/llvm-project/clang/test/CodeGen/X86/avx512fp16-complex-abi.c`
Purpose: targeted ABI test for `_Complex _Float16` on 32-bit Linux with AVX512-FP16 enabled.

Important symbols/configuration:
- Single function `f16(_Complex _Float16 A, _Complex _Float16 B)`.
- `RUN` line uses `-triple i386-unknown-linux-gnu -target-feature +avx512fp16`.
- The check expects return type `<2 x half>` and byval arguments shaped as `{ half, half }`.

Dependencies:
- Clang complex-half lowering and 32-bit x86 ABI rules.

Integration role:
- Locks down the ABI representation so the backend can return the complex-half result in `xmm0`, as the source comment states.
- Serves as a narrow regression for half-complex calling convention, separate from the larger aggregate ABI file.

Risks:
- ABI details here are target- and type-specific; small classifier changes will break the check.
- Because the file is minimal, it only covers one return/pass pattern.

Study notes:
- The essential rule under test is that `_Complex _Float16` is treated as a packed two-half value in IR, not spilled into a larger aggregate form.
