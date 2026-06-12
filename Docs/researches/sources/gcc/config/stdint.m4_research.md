# Research: sources/gcc/config/stdint.m4

## Purpose
`stdint.m4` is the largest integer-type portability layer in this subset. It can both require fixed-width integer typedef probes and generate a fallback `stdint`-style header when the system headers are incomplete or conflicting.

## Important APIs/Data Structures
The file defines `GCC_STDINT_TYPES` and `GCC_HEADER_STDINT`. `GCC_STDINT_TYPES` requires a full set of `AC_TYPE_*` checks for signed and unsigned fixed-width, max-width, and pointer-width integer types. `GCC_HEADER_STDINT` tracks `acx_cv_header_stdint`, `acx_cv_header_stdint_kind`, multiple `ac_cv_type_*` cache entries, and emits a generated header guarded by `GCC_GENERATED_STDINT_H`.

## Control Flow
The macro first searches `stdint.h`, `inttypes.h`, `sys/inttypes.h`, and possibly `sys/types.h` for a complete or mostly complete type set, progressively relaxing expectations from full `uintmax_t`/`uintptr_t` support to incomplete or `u_intXX_t`-style environments. It records which header family is usable, checks fundamental type sizes like `void *`, `long`, `int`, `short`, and `char` as needed, and finally emits a generated header that either includes a suitable system header or synthesizes the missing typedefs and limit macros around the discovered type widths.

## Dependencies
This file depends on Autoconf integer-type probes, compile-time type checks, and the compiler’s exact data-model sizes. It also assumes consumers can include a generated header in place of a missing or broken system `<stdint.h>`.

## Integration Points
Projects use this macro when they need a reliable, installable integer-type header that smooths over system differences without forcing every source file to duplicate portability logic.

## Risks
The generated header logic is intricate and sensitive to cached type results, header conflicts, and unusual ABIs. A wrong conclusion here can poison many downstream compilation units because the generated header becomes foundational.

## Test/Build Signals
Configure emits a series of `looking for ... stdint.h` diagnostics and a summary of what will be included in the generated header. Successful downstream compilation against the emitted header is the real confirmation that the type model was inferred correctly.
