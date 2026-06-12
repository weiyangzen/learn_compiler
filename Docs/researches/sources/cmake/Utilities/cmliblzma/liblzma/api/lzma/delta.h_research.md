# Research: sources/cmake/Utilities/cmliblzma/liblzma/api/lzma/delta.h

## Purpose
This header declares the Delta filter used in liblzma filter chains. Delta preprocessing is intended for byte-oriented data with regular positional correlation, such as image pixels or PCM audio.

## Important APIs/data structures
It exports `LZMA_FILTER_DELTA`, the enum `lzma_delta_type` with current value `LZMA_DELTA_TYPE_BYTE`, and the options struct `lzma_options_delta` containing `type`, `dist`, and reserved ABI padding. It also defines `LZMA_DELTA_DIST_MIN` and `LZMA_DELTA_DIST_MAX`.

## Control flow
There is no runtime code in the header. Callers place `LZMA_FILTER_DELTA` in a `lzma_filter` chain and provide `lzma_options_delta` to both encoder and decoder. The only currently valid control choice is a byte-wise delta with a caller-selected distance.

## Dependencies
The header depends on `LZMA_H_INTERNAL` and the common filter-chain conventions from `filter.h` and `vli.h`.

## Integration points
Delta options are consumed by raw, block, and container APIs through `lzma_filter` arrays. The examples in comments connect it directly to domain-specific encodings like stereo audio and RGB image data.

## Risks
The constraints are narrow: `type` must effectively remain `LZMA_DELTA_TYPE_BYTE`, and wrong `dist` values degrade results or break decode compatibility. Because the struct reserves future ABI space, callers should avoid touching undocumented fields.

## Test/build signals
The main signals are encode/decode round-trips at minimum and maximum distances and validation of out-of-range option handling. Since the file is declarative, tests mostly prove other filter APIs honor these contracts.
