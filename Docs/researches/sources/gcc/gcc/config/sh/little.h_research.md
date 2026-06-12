# Research: sources/gcc/gcc/config/sh/little.h

## Purpose
This header selects little-endian as the default byte order for SH targets that include it. It is a minimal subtarget toggle used by the broader SH configuration stack.

## Important APIs/Data Structures
- `TARGET_ENDIAN_DEFAULT MASK_LITTLE_ENDIAN` is the only substantive definition.
- No functions, structs, or helper macros are introduced beyond that default.

## Control Flow
- Inclusion sets the default endianness seen by other SH headers and backend code.
- Later driver specs and linker-emulation selection use that value to choose the little-endian multilib and ELF emulation.

## Dependencies
- Depends on `MASK_LITTLE_ENDIAN` being defined by the common SH target headers.
- Works only as part of a larger SH configuration; alone it does not define any ABI behavior.

## Integration Points
- Commonly paired with SH ELF, Linux, or NetBSD headers to form a little-endian target variant.
- Indirectly affects symbol relocation, linker emulation strings, and code-generation assumptions in the rest of the backend.

## Risks
- Endianness defaults are ABI-critical, so accidental inclusion or omission changes object compatibility globally.
- Include-order mistakes can leave downstream headers using the wrong linker emulation or library multilib.

## Test/Build Signals
- The expected signal is that little-endian multilibs choose the correct emulation and produce little-endian objects.
- Link and object-inspection tests should confirm byte order across startup objects, libraries, and generated code.
