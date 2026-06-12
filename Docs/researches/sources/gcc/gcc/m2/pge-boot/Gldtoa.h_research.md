# Research: sources/gcc/gcc/m2/pge-boot/Gldtoa.h

## Purpose
This header declares the long-double string-conversion API used by gm2 runtime code. It mirrors the shape of the `double` dtoa header while specializing for `long double`.

## Important APIs/Data Structures
It exports the `ldtoa_Mode` enum with `ldtoa_maxsignificant` and `ldtoa_decimaldigits`, plus `ldtoa_strtold` and `ldtoa_ldtoa`. Like the double variant, formatting returns a raw pointer and reports decimal-point position and sign separately.

## Control Flow
The API expects callers to choose a formatting mode, request conversion, and then reconstruct the final numeric presentation from the returned digit string plus out-parameters. Parsing exposes success through a boolean out-parameter.

## Dependencies
The header depends on `stdbool.h` and gm2 linkage boilerplate only. It intentionally hides the shared dependency on dtoa helper routines present in the implementation.

## Integration Points
This header is consumed by `StringConvert` and implemented in `Gldtoa.cc`. It is the long-real half of the dtoa bridge used by higher-level formatting code.

## Risks
The opaque `void *` return type again leaves allocation ownership implicit. Compatibility also depends on the enum values and formatting modes staying synchronized with the implementation.

## Test/Build Signals
Build stability centers on type and enum compatibility. Runtime tests should validate parse success/failure handling, returned string ownership, and decimal metadata correctness.
