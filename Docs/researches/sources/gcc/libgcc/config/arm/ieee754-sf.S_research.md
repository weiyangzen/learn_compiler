# Research: sources/gcc/libgcc/config/arm/ieee754-sf.S

## Purpose
This file provides ARM libgcc software IEEE-754 single-precision routines for targets that need soft-float support. It implements arithmetic, comparisons, and integer/float conversions for `float`, with ARM EABI aliases where required.

## Important APIs/data structures
- Arithmetic exports: `negsf2`, `addsf3`, `subsf3`, `mulsf3`, `divsf3`.
- EABI aliases: `__aeabi_fneg`, `__aeabi_fadd`, `__aeabi_fsub`, `__aeabi_fmul`, `__aeabi_fdiv`.
- Conversion exports: `floatunsisf`, `floatsisf`, `floatundisf`, `floatdisf`, `fixsfsi`, `fixunssfsi`.
- Comparison exports: `gtsf2`, `ltsf2`, `cmpsf2`, `unordsf2`, plus predicate wrappers like `__aeabi_fcmpeq`, `__aeabi_fcmplt`, `__aeabi_fcmpgt`.
- Uses plain ARM registers rather than explicit structs; the encoded float bits in `r0`/`r1` are the key data representation.

## Control flow
- `addsf3`/`subsf3` first classify inputs as zero, equal, INF, or NaN, then order operands by exponent difference, sign-extend significands into integers, align, add/subtract, normalize, and round.
- Labels such as `Lad_s`, `Lad_i`, `Lad_d`, and `Lad_o` split special-case handling for zeros, NaNs/INFs, denormals, and overflow.
- `mulsf3` and `divsf3` follow the same pattern: unpack sign/exponent/fraction, perform integer-domain mantissa math, normalize, then merge sign/exponent/fraction back into IEEE-754 form.
- Comparison helpers convert operand classes into ordered/unordered compare outcomes and then feed EABI boolean wrappers that map comparison results into required return conventions.
- Integer conversion helpers normalize integer magnitude with `clz` or manual bit counting, derive the float exponent, and round based on shifted-out bits.
- Float-to-integer helpers decode sign and exponent, reject too-small values as zero, saturate oversized values to ABI-specific maxima, and special-case NaN conversion.

## Dependencies
- Depends on `lib1funcs.S` for function-entry macros, condition helpers, return macros, and shift helper macros.
- Is textually included by `lib1funcs.S` under soft-float build selectors.
- Shares design conventions with `ieee754-df.S`, but is simpler because mantissas fit more naturally in a single word.

## Integration points
- Acts as the single-precision soft-float backend for GCC-generated ARM code.
- EABI aliases let the same implementation satisfy both generic libgcc symbols and ARM-specific ABI entry points.
- `floatdisf`/`floatundisf` and similar routines connect integer libgcc helpers with floating-point lowering.
- Boolean comparison wrappers are used by compiler-emitted calls for floating relational operators.

## Risks
- The file intentionally prioritizes speed over readability; control flow depends on condition flags and shared labels, making maintenance error-prone.
- Comments note only default rounding mode is performance-tuned and exceptions are not supported here.
- NaN/INF handling is manual and bit-level, so even minor changes can alter quiet-NaN propagation or unordered comparison behavior.
- Backtrace/unwind metadata uses explicit CFI blocks; edits around prologues/epilogues can break debug/unwind consumers.

## Test/build signals
- `ARM_FUNC_ALIAS` lines show the exported ABI surface expected by the compiler and linker.
- Comments document intended rounding/error properties, giving reviewers a behavior contract.
- Conditional assembly on `L_arm_*` feature selectors indicates libgcc builds instantiate only the needed routines for each multilib.
