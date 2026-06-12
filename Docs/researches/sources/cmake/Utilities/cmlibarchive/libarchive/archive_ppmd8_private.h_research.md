# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_ppmd8_private.h

## Purpose
Declares the private data model and callable interface for the PPMd8 codec implementation.

## Important APIs/data structures
- Bounds and configuration constants: `PPMD8_MIN_ORDER`, `PPMD8_MAX_ORDER`, and restore-method enum values.
- `CPpmd8_Context` packed layout and `CPpmd8_Context_Ref` indirection type.
- `CPpmd8`: full codec state including range-coder registers, restore policy, free-list stamps, and context/probability tables.
- Inline-style helper macros such as `Ppmd8_WasAllocated`, `Ppmd8_GetPtr`, `Ppmd8_GetContext`, `Ppmd8_GetStats`, `Ppmd8_GetBinSumm`, and range coder init/finished checks.
- Function declarations for construction, allocation, model update, decode/encode, and `extern const IPpmd8 __archive_ppmd8_functions`.

## Control flow
This header encodes the structure layout and callable surface expected by `archive_ppmd8.c`. Callers allocate a `CPpmd8`, initialize it, then invoke decode-related functions directly or through the exported function table.

## Dependencies
- `archive_ppmd_private.h` for common types and byte-stream abstractions.
- The implementation file for actual behavior.

## Integration points
Used by internal libarchive code that wraps the PPMd8 codec, and by `archive_ppmd8.c` itself. It is the codec's private ABI description.

## Risks
The `#pragma pack(push, 1)` context layout and offset-based pointer abstraction are brittle and must stay synchronized with algorithm code. The comment about disabled FREEZE compatibility highlights format-compatibility pitfalls that callers need to respect.

## Test/build signals
Compilation across compilers that honor the packing pragmas is important. Integration tests should exercise the exported function table and confirm streams decode correctly with the declared state layout.

