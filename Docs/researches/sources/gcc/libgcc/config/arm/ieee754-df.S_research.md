# Research: sources/gcc/libgcc/config/arm/ieee754-df.S

## Purpose
This assembly file implements ARM libgcc software double-precision IEEE-754 helpers used when hardware floating-point instructions are unavailable or ABI rules require libcall entry points. It covers arithmetic, conversions, comparisons, and EABI wrapper names for `double`.

## Important APIs/data structures
- Exported arithmetic entry points: `negdf2`, `adddf3`, `subdf3`, `muldf3`, `divdf3`.
- EABI aliases: `__aeabi_dneg`, `__aeabi_dadd`, `__aeabi_dsub`, `__aeabi_dmul`, `__aeabi_ddiv`, plus comparison aliases such as `__aeabi_dcmpeq`.
- Conversion entry points: `floatunsidf`, `floatsidf`, `extendsfdf2`, `floatundidf`, `floatdidf`, `fixdfsi`, `fixunsdfsi`, `truncdfsf2`.
- Comparison helpers: `gtdf2`, `ltdf2`, `cmpdf2`, `unorddf2`.
- Register naming macros abstract argument word order for little- vs big-endian ARM: `xh/xl` and `yh/yl`.

## Control flow
- Each operation starts with fast-path classification of operands by sign/exponent/fraction bits.
- `adddf3`/`subdf3` normalize operand ordering by exponent, convert significands into signed integers, align the smaller operand, add/subtract, then renormalize and round back into IEEE-754 encoding.
- Special blocks labeled `Lad_s`, `Lad_i`, `Lad_d`, and `Lad_o` handle zero/equal operands, INF/NAN propagation, denormals, and overflow to signed infinity.
- `muldf3` extracts signs and exponents, multiplies mantissas in integer space, normalizes the product, then branches to special handling for zero, infinity, and NaN cases.
- `divdf3` performs restoring-style quotient generation on normalized mantissas and has explicit branches for divide-by-zero, denormal inputs, and NaN/INF combinations.
- Comparison helpers canonicalize signs and exponents, detect unordered NaN cases, and return libgcc/EABI-specific comparison codes.
- Conversion helpers count leading zeros or use `clz`, normalize integer inputs, shift mantissas into place, and round ties according to the default rounding scheme documented in comments.

## Dependencies
- Relies on macros from `lib1funcs.S` such as `ARM_FUNC_START`, `RET`, `RETLDM`, `shift1`, `shiftop`, `do_it`, and CFI helpers.
- Included into `lib1funcs.S` rather than assembled as a standalone top-level translation unit in normal libgcc builds.
- Assumes only default rounding-mode-oriented behavior; comments state exceptions are not implemented here.

## Integration points
- Supplies core soft-float runtime routines consumed by GCC-generated code for ARM targets without full hardware FP support.
- EABI aliases make the same implementations satisfy ARM ABI symbol contracts.
- `extendsfdf2` and `truncdfsf2` bridge this file with single-precision soft-float flows from `ieee754-sf.S`.
- Comparison wrappers integrate with language runtimes and compiler-generated branching sequences that expect libgcc compare return conventions.

## Risks
- Highly optimized assembly is structured around shared labels and condition-code state, so small edits can silently break normalization or rounding paths.
- Endianness abstraction is macro-based; any misunderstanding of `xh/xl` and `yh/yl` ordering will produce cross-endian regressions.
- Comments explicitly say exception behavior is not implemented, so consumers requiring full IEEE status-flag semantics must rely on other layers.
- CFI state is manually maintained across shared label regions; unwinding/backtracing can regress if branch structure changes.

## Test/build signals
- Presence of `.cfi_sections .debug_frame` and explicit CFI directives indicates unwinding correctness matters for these helpers.
- `ARM_FUNC_ALIAS` definitions show expected exported ABI surface and symbol names.
- Inclusion from `lib1funcs.S` means successful assembly depends on the libgcc multilib configuration macros (`L_arm_*` selectors, ARM/Thumb mode, endianness).
