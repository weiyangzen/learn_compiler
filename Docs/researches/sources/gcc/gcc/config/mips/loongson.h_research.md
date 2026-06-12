# Research: sources/gcc/gcc/config/mips/loongson.h

## Purpose
This compatibility header preserves the historical `loongson.h` include path while redirecting users to `loongson-mmiintrin.h`.

## Important APIs/Data Structures
- If `_GCC_LOONGSON_MMIINTRIN_H` is not already defined, it emits a deprecation warning and includes `loongson-mmiintrin.h`.

## Control Flow
At preprocessing time, the header either does nothing if the new intrinsic header is already active or warns and includes it otherwise.

## Dependencies
- Depends directly on `loongson-mmiintrin.h`.

## Integration Points
- Provides source compatibility for existing codebases including the old header name.

## Risks
- The warning states deprecation without a migration period guarantee, so downstream code relying on the old include path should move.

## Test/Build Signals
Signals are successful inclusion compatibility and the expected warning behavior when the legacy header path is used.
