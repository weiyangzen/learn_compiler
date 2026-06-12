# Research: sources/gcc/libgcc/config/rs6000/ibm-ldouble.c

## Purpose
Implements IBM double-double `long double` arithmetic, comparison, negation, and conversion helpers used on PowerPC and Darwin/AIX-style IBM128 environments.

## Important APIs/data structures
- Exports helpers such as `__gcc_qadd`, `__gcc_qsub`, `__gcc_qmul`, `__gcc_qdiv`, `__gcc_qneg`, `__gcc_qeq`, `__gcc_qle`, `__gcc_qge`, `__gcc_stoq`, `__gcc_dtoq`, `__gcc_qtos`, `__gcc_qtod`, `__gcc_qtoi`, `__gcc_qtou`, `__gcc_itoq`, `__gcc_utoq`, and `__gcc_qunord` depending on build options.
- Defines `IBM128_TYPE`, `pack_ldouble`, and internal helper `ldouble_qadd_internal`.
- Optionally emits compatibility symbol versions for old `_xlq*` names in shared ELF builds.

## Control flow
- Addition/subtraction use Kahan-style double-double summation to maintain a normalized high/low pair.
- Multiplication and division compute the high product/quotient in double precision, use fused multiply-subtract when available for error terms, and then reconstruct the low component.
- Conversion and comparison helpers pack/unpack the double-double representation and apply IBM128-specific conventions for zeros, infinities, and NaNs.

## Dependencies
- Uses compiler builtins, optional inline assembly for `fmsub`, and, in soft-double fallback paths, soft-fp headers.

## Integration points
- Supplies legacy IBM long-double runtime support alongside the newer IEEE-128 subsystem, and conversion glue in `quad-float128.h` interoperates with it.

## Risks
- Numerical correctness depends on preserving double-double normalization invariants.
- Different build branches exist for hardware FPRs versus `_SOFT_DOUBLE`/`__NO_FPRS__`, which broadens the test surface.

## Test/build signals
- Essential tests compare arithmetic accuracy, ordering, and conversions against reference double-double behavior, including infinities, NaNs, and signed zero.

