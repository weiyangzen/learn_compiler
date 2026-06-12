# Research: sources/cmake/Utilities/cmliblzma/liblzma/delta/delta_encoder.h

## Purpose
Declares the Delta encoder hooks used by liblzma’s raw-encoder and property-serialization paths.

## Important APIs/Data Structures
- `lzma_delta_encoder_init()`: encoder initializer declaration.
- `lzma_delta_props_encode()`: declaration for writing the 1-byte Delta property block.

## Control Flow
The header itself has no runtime logic; it exposes the two entry points implemented in `delta_encoder.c`.

## Dependencies
Includes `delta_common.h` to share base Delta declarations and common liblzma types.

## Integration Points
Used by raw encoder registration and any code that serializes Delta filter properties into container metadata.

## Risks
Property serialization is only meaningful if callers validated options first. This header is thin, so most risk is API drift rather than local behavior.

## Test/Build Signals
Compile/link correctness is the main direct signal. Runtime validation comes indirectly from Delta encoder tests and filter-chain round trips.
