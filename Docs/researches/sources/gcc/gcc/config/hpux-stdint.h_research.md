# Research: sources/gcc/gcc/config/hpux-stdint.h

## Purpose
This header defines target-specific `stdint.h` type mappings for HP-UX, specifically noted as appropriate for `ia64-hp-hpux11.23`. It tells GCC’s fixed-width integer machinery which underlying C types should back the standard integer typedef families.

## Important APIs/data structures
The file is entirely macro-based. Important definitions include `SIG_ATOMIC_TYPE`, the `INTN_TYPE` and `UINTN_TYPE` family, the `INT_LEASTN_TYPE` and `INT_FASTN_TYPE` families, plus `INTPTR_TYPE` and `UINTPTR_TYPE`. Several mappings depend on `LONG_TYPE_SIZE`.

## Control flow
There is no runtime flow. The header is consumed during target configuration and header generation so that GCC can synthesize conforming `stdint.h` typedefs and constants for HP-UX.

## Dependencies
It depends on the surrounding GCC stdint-generation framework and on `LONG_TYPE_SIZE` being set correctly by the active target configuration.

## Integration points
This header integrates with GCC’s fixincludes/stdint generation path rather than code generation directly. It affects the public C type model seen by user code compiled for HP-UX.

## Risks
Any wrong mapping here becomes an ABI and standards-conformance issue for every compiled program that includes `<stdint.h>`. The conditional use of `long` vs `long long` for 64-bit types is especially important because it must align with the HP-UX ABI and libcs.

## Test/build signals
The main signals are successful generation of target headers and compile-time checks that `sizeof` and signedness for the fixed-width typedefs match expectations. Cross-checks against system headers on HP-UX are particularly valuable.
