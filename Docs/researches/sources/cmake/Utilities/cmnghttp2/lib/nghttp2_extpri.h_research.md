# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_extpri.h

## Purpose
This header defines the compact encoding contract for nghttp2’s extended priority representation. It documents how urgency and incremental delivery preference are packed into a single byte and exposes helpers for converting between that byte and `nghttp2_extpri`.

## Important APIs/Data Structures
- `NGHTTP2_EXTPRI_INC_MASK`: bit mask for the incremental flag in the encoded byte.
- `nghttp2_extpri_to_uint8` / `nghttp2_extpri_from_uint8`: conversion APIs implemented in `nghttp2_extpri.c`.
- `nghttp2_extpri_uint8_urgency(PRI)` and `nghttp2_extpri_uint8_inc(PRI)`: extraction macros for callers that already have a packed byte.
- The underlying `nghttp2_extpri` struct is imported from `<nghttp2/nghttp2.h>`.

## Control Flow
The header describes a simple two-way representation flow: callers can either use the functions to pack/unpack a struct or use the macros to inspect packed bytes directly. There is no runtime logic here beyond macro expansion, but it codifies the bit-level format relied on by the implementation.

## Dependencies
- `<nghttp2/nghttp2.h>` for the `nghttp2_extpri` type.
- Optional `config.h`.

## Integration Points
- `nghttp2_extpri.c` implements the declared conversion routines.
- Any extension frame logic or header processing that stores the compact priority signal can use these macros instead of open-coded bit manipulation.

## Risks
- Macros and functions expose a raw encoding contract without range checks; invalid urgency values can still be encoded.
- The header comment for `nghttp2_extpri_from_uint8` contains a typo (`intto`), which is harmless at runtime but a small documentation quality signal.

## Test/Build Signals
- The primary validation is compile-time consistency between macros and implementation plus runtime round-trip checks.
- Because the representation is tiny and stable, regressions are most likely to surface through protocol interop tests rather than dedicated stress cases in this file.
