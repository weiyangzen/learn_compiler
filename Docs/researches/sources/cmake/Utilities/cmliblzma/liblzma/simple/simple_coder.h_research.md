# Research: sources/cmake/Utilities/cmliblzma/liblzma/simple/simple_coder.h

## Purpose
Declares the filter-chain initializer functions for all supported BCJ/simple architectures.

## Important APIs/data structures
- Encoder/decoder init declarations for:
  - x86
  - PowerPC
  - IA-64
  - ARM
  - ARM-Thumb
  - ARM64
  - SPARC
  - RISC-V

## Control flow
No implementation logic is present. The header defines the uniform constructor surface used by raw filter-chain setup code: each architecture exposes one encoder initializer and one decoder initializer, all taking `lzma_next_coder`, allocator, and filter-info arguments.

## Dependencies
- Includes `common.h`.

## Integration points
- Included by `simple_private.h`, `simple_encoder.h`, and `simple_decoder.h`.
- Consumed by higher-level raw filter registration code that maps filter IDs to architecture-specific init functions.

## Risks
- The API list must stay in sync with the actually compiled architecture files and any filter-ID dispatch tables elsewhere in liblzma.

## Test/build signals
- Build signal: this header is the architecture inventory for the simple-filter subsystem.
- Runtime-related signal: uniform signatures make it easy to plug any BCJ filter into the same wrapper path.
