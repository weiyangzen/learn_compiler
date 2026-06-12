# Research: sources/cmake/Utilities/cmliblzma/liblzma/simple/sparc.c

## Purpose
Implements the SPARC simple filter that rewrites branch/call displacements into a more compressible normalized form.

## Important APIs/data structures
- Transformer `sparc_code(...)`.
- Helper `sparc_coder_init(...)`.
- Exported initializers:
  - `lzma_simple_sparc_encoder_init(...)`
  - `lzma_simple_sparc_decoder_init(...)`

## Control flow
The filter scans 4-byte big-endian instructions, matches two SPARC branch patterns, reconstructs the 30-bit shifted address field, converts between relative and absolute addressing using `now_pos + i`, reapplies SPARC-specific sign shaping, and writes the transformed instruction bytes back. Initialization registers the transform with 4-byte alignment through the shared wrapper.

## Dependencies
- Includes `simple_private.h`.
- Uses the generic simple-filter wrapper.

## Integration points
- One of liblzma’s optional BCJ filters for SPARC executables.

## Risks
- The sign-reconstruction expression is architecture-specific and compact; edits here are easy to get wrong.
- Like other BCJ filters, it uses lightweight pattern checks and may trigger on non-code bytes.

## Test/build signals
- Build signal: exports are gated by `HAVE_ENCODER_SPARC` and `HAVE_DECODER_SPARC`.
- Runtime signal: alignment and fixed-width instruction stepping are part of the filter contract.
