# Research: sources/gcc/libgcc/fp-bit.h

## Purpose
`fp-bit.h` parameterizes `fp-bit.c` for float, double, and selected extended modes. It defines machine-mode typedefs, numeric layout constants, ABI symbol names, and which fine-grained helper functions are compiled.

## Important APIs/data structures
- Type aliases: `SFtype`, `DFtype`, optional `TFtype`, signed/unsigned integer helper types, and `CMPtype`.
- Fine-grained library selectors: `L_pack_df`, `L_addsub_sf`, `L_mul_df`, `L_compare_sf`, and many related `L_*` macros when `FINE_GRAINED_LIBRARIES` is not defined.
- Format constants: `EXPBITS`, `EXPBIAS`, `FRACBITS`, `EXPMAX`, `QUIET_NAN`, `FRAC_NBITS`, `FRACHIGH`, `NGARDS`, and related rounding masks.
- Symbol-renaming macros bind generic names like `add`, `divide`, `usi_to_float`, and `float_to_si` to libgcc ABI names such as `__addsf3` or `__fixdfsi`.

## Control flow
- No runtime control flow exists here; it is all compile-time specialization.
- The header first enables default fine-grained helper sets, then detects whether TF modes are relevant, then chooses one of the `TFLOAT`, `FLOAT`, or default double configurations.
- Once a format is chosen, it defines the representation constants and exports the generic function-name aliases that `fp-bit.c` implements.

## Dependencies
- Depends on compiler-provided macros such as `__LDBL_MANT_DIG__`, `__FLOAT_WORD_ORDER__`, `__BYTE_ORDER__`, and target-specific `__libgcc_cmp_return__`.
- Requires GCC machine-mode attributes and the target’s understanding of TF/XF support.
- Assumes the existence of `fp_number_type` and `FLO_union_type` definitions later in the file that match the selected format widths.

## Integration points
- Serves as the ABI-selection layer for `fp-bit.c`.
- Lets the build choose monolithic or fine-grained object emission without changing the C implementation.
- Aligns GCC expander expectations with actual exported libgcc symbol names across SF/DF/TF builds.

## Risks
- The header encodes many assumptions about long-double layouts and word ordering; unsupported combinations can miscompile or trigger the explicit TFLOAT error.
- A typo in selector macros can silently omit helpers or bind generic names to the wrong ABI symbol.
- Endianness compensation is centralized here, so target configuration mistakes propagate to every floating helper.

## Test/build signals
- Compile-time errors for unsupported TFLOAT configurations are an intended safety signal.
- Validation should confirm that the generated object set exports the exact helper names the compiler expects for each precision.
- Cross-endian and float-word-order-mismatch targets deserve special regression coverage.
