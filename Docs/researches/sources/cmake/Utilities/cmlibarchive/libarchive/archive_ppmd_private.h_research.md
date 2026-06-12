# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_ppmd_private.h

## Purpose
Provides shared integer types, byte-stream interfaces, probability macros, and core state structures used by both PPMd7 and PPMd8 implementations.

## Important APIs/data structures
- Portable type aliases: `Byte`, `Int16`, `UInt16`, `Int32`, `UInt32`, `Int64`, `UInt64`, `Bool`.
- Stream interfaces: `IByteIn` and `IByteOut`, which wrap `archive_read` and `archive_write` callbacks.
- CPU/word-size detection macros such as `MY_CPU_X86`, `MY_CPU_32BIT`, and `PPMD_32BIT`.
- Probability helpers: `PPMD_GET_MEAN`, `PPMD_UPDATE_PROB_0`, `PPMD_UPDATE_PROB_1`, and index constants `PPMD_N1..PPMD_NUM_INDEXES`.
- Shared model pieces: `CPpmd_See`, `CPpmd_State`, and reference typedefs (`CPpmd_State_Ref`, `CPpmd_Void_Ref`, `CPpmd_Byte_Ref`).

## Control flow
There is no runtime control flow beyond macros. The header defines how the codec implementations interpret byte streams, references, and probability updates, and whether they store references as raw pointers or 32-bit offsets.

## Dependencies
- `<stddef.h>`.
- `archive_read_private.h` for `struct archive_read` and `struct archive_write` visibility.

## Integration points
Included by both private codec headers and therefore by both codec implementations. It forms the shared substrate that keeps the two PPMd variants consistent where they intentionally overlap.

## Risks
The architecture-detection and type-width assumptions are fundamental to codec correctness. If `PPMD_32BIT` or integer typedefs are wrong for a target, pointer/reference handling can fail catastrophically. The header also reaches into archive read/write internals, tightening coupling between compression code and archive core types.

## Test/build signals
Cross-architecture compilation and codec regression tests are the main signals. Building on compilers with unusual integer model macros is especially valuable because many definitions are conditional.

