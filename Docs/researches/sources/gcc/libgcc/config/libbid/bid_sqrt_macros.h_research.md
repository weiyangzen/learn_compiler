# Research: sources/gcc/libgcc/config/libbid/bid_sqrt_macros.h

## Purpose
This header provides inline square-root helpers for BID decimal code that needs a fast integer square root over 128-bit and 256-bit coefficient representations. It offers an x87 extended-precision path and a pure-double fallback path with corrective refinement.

## Important APIs/Data Structures
- The main inline entry points are `short_sqrt128(UINT128)` and `long_sqrt128(UINT128 *pCS, UINT256 C256)`.
- `DOUBLE_EXTENDED_ON` selects between an 80-bit floating-point implementation using `BINARY80`/`SQRT80` and a fallback using `double` plus reciprocal-sqrt refinement.
- Wide integer temporaries such as `UINT256`, `UINT320`, `UINT384`, `UINT512`, and helper unions like `int_float`/`int_double` support packing between floating and multiword integer domains.
- The `FENCE` macro is used to discourage compiler reordering around numerically sensitive accumulation and correction steps.

## Control Flow
- Both implementations first build a floating approximation of the wide integer input by scaling and summing 64-bit limbs.
- The extended path calls `SQRT80`, extracts high and low 64-bit chunks of the result, then applies a correction term computed from `C256 - S^2`.
- The fallback path computes an approximate reciprocal square root with `1.0 / sqrt(lx)`, forms scaled products such as `A*RS^2` and `A*RS*eps`, and shifts the refined result back down to an integer coefficient.
- The long form updates `*pCS` with a corrected multiword square-root estimate suitable for subsequent BID normalization and rounding.

## Dependencies
- The header depends on libbid integer helpers such as `__mul_64x128_to_192`, `__mul_64x256_to_320`, `__shr_128`, and carry/borrow macros defined elsewhere.
- The x87 branch requires `SQRT80` and `BINARY80` support from the surrounding BID platform configuration.
- Comments explicitly note an endianness dependency in the extended-precision correction logic.

## Integration Points
- These helpers are intended to be inlined into BID square-root code rather than called as separate translation-unit symbols.
- They bridge the decimal coefficient world and the host floating-point unit, giving libbid a practical way to seed or approximate decimal square roots.
- The two branches let libbid support hosts with richer extended precision and hosts limited to standard double precision.

## Risks
- The comment `little endian code only` marks a concrete portability risk in the x87 correction path.
- The algorithm leans on floating-point approximations plus corrective arithmetic; insufficient fencing or optimizer reordering could perturb numerically delicate steps.
- The fallback implementation is dense and shift-heavy, so mistakes in scaling constants or limb extraction would be hard to diagnose from symptoms alone.

## Test/Build Signals
- There are no standalone tests here; confidence comes from BID sqrt regression coverage and successful compilation of both precision branches.
- Build failures would surface quickly if the expected wide-multiply helpers or type definitions are missing from the target BID configuration.
- Cross-endian or no-x87 target testing is especially important because the file contains branch-specific portability assumptions.
