# Research: sources/cmake/Utilities/cmliblzma/liblzma/delta/delta_common.h

## Purpose
Provides the shared Delta-filter declaration layer used by the encoder, decoder, and private Delta internals.

## Important APIs/Data Structures
- `lzma_delta_coder_memusage(const void *options)`: declaration for the shared option validator / size estimator.

## Control Flow
No runtime control flow exists here; this header only exposes the common Delta memusage routine.

## Dependencies
Includes `common.h` so that the Delta code gets access to liblzma base types and filter-chain definitions.

## Integration Points
Included by `delta_decoder.h`, `delta_encoder.h`, and `delta_private.h`, making it the small public-facing common contract for Delta support.

## Risks
Any signature or include change here ripples into all Delta compilation units. Since it is the common header, keeping it minimal reduces coupling.

## Test/Build Signals
Build correctness is the main signal. Runtime coverage comes indirectly through the Delta encoder/decoder units that include it.
