# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_option.h

## Purpose
This header defines the internal layout of `nghttp2_option` and the bitmask enum that records which configuration fields were explicitly set by the caller.

## Important APIs/Data Structures
- `nghttp2_option_flag` enumerates all known option bits, including window-update behavior, HTTP messaging, extension reception, limits, fallback priority behavior, whitespace validation, and rate limiting.
- `struct nghttp2_option` stores:
  - integer and size-based limits,
  - rate-limit burst/rate pairs,
  - boolean feature toggles,
  - extension-type bitmasks and byte arrays,
  - `opt_set_mask` as the source of truth for whether a field is active.

## Control Flow
- No executable control flow appears here, but the struct layout encodes the session configuration contract:
  - zero values are not enough by themselves,
  - consumers must check `opt_set_mask` before honoring a field.

## Dependencies
- Includes public `nghttp2/nghttp2.h` for integer types and public constants.
- Uses `HAVE_CONFIG_H` pattern like the rest of the library.

## Integration Points
- `nghttp2_option.c` writes these fields.
- Session initialization code reads them to populate runtime state.
- Extension handling, flow-control behavior, header validation strictness, and rate-limiting logic all depend on fields declared here.

## Risks
- The internal struct layout must stay synchronized with the mutator implementation and any session-copy logic.
- Adding a field without a corresponding mask bit or consumer path would create dead configuration.
- Because the struct is visible to internal code, direct field access can bypass intended mask checks.

## Test/Build Signals
- Compilation will catch missing field or enum references across the option and session code.
- Runtime confidence depends on tests that verify each mask-controlled behavior can be toggled independently.
