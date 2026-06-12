# Research: sources/cmake/Utilities/cmliblzma/liblzma/delta/delta_decoder.h

## Purpose
Declares the Delta decoder entry points used by liblzma’s raw-decoder and filter-property machinery.

## Important APIs/Data Structures
- `lzma_delta_decoder_init()`: filter-chain initializer declaration.
- `lzma_delta_props_decode()`: property decoder declaration for 1-byte Delta options.

## Control Flow
There is no runtime control flow in the header itself; it exposes the two decoder hooks implemented in `delta_decoder.c`.

## Dependencies
Includes `delta_common.h` so decoder users also inherit the shared Delta type context.

## Integration Points
Consumed by raw-decoder setup code and any internal component that needs to materialize Delta options from serialized properties.

## Risks
Header/API drift would break raw filter registration. The narrow property format means callers must always pair this with a 1-byte props buffer.

## Test/Build Signals
Compile-time inclusion and linkage against `delta_decoder.c` are the direct signals; runtime signals come from raw Delta decode tests.
