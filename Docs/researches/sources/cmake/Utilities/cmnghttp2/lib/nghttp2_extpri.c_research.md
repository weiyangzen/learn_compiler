# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_extpri.c

## Purpose
This file implements compact helpers for HTTP priority extension values represented by `nghttp2_extpri`. It converts between the struct form, a packed one-byte representation, and the textual `Priority` field parser exposed by the HTTP helper layer.

## Important APIs/Data Structures
- `nghttp2_extpri_to_uint8`: packs `extpri->inc` into bit 7 and `extpri->urgency` into the low bits.
- `nghttp2_extpri_from_uint8`: inverse operation using extraction macros from the header.
- `nghttp2_extpri_parse_priority`: delegates parsing of a textual priority field to `nghttp2_http_parse_priority`.
- The data structure `nghttp2_extpri` itself comes from the public nghttp2 API.

## Control Flow
The encode/decode helpers are direct bit-manipulation routines with no branching beyond macro logic. Parsing flow is intentionally delegated: this file receives raw bytes and length, forwards them to the HTTP parser, and returns that result unchanged.

## Dependencies
- `nghttp2_extpri.h` for macros and declarations.
- `nghttp2_http.h` for `nghttp2_http_parse_priority`.

## Integration Points
- Frame or header logic that needs to serialize/deserialize the compact priority extension byte can call the conversion helpers here.
- Textual priority header parsing is centralized in the HTTP parser, so this file is a thin bridge rather than owning the grammar.

## Risks
- The packer assumes caller-provided `urgency` already fits the expected low-bit range; there is no local validation.
- Semantic correctness of `nghttp2_extpri_parse_priority` depends entirely on the delegated HTTP parser.

## Test/Build Signals
- Round-trip tests between struct and packed byte should be straightforward and are the main local correctness signal.
- Parser behavior should be validated indirectly through HTTP priority parsing tests because this file only forwards to another module.
