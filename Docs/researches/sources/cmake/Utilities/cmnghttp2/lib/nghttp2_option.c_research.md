# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_option.c

## Purpose
This file implements construction, destruction, and per-field mutators for `nghttp2_option`, the configuration object used to customize session behavior before session creation.

## Important APIs/Data Structures
- Lifecycle: `nghttp2_option_new`, `nghttp2_option_del`.
- Mutators set both a value and the corresponding `opt_set_mask` bit, including:
  - flow-control and protocol toggles,
  - limits such as `peer_max_concurrent_streams`, `max_settings`, `max_continuations`,
  - extension type enablement,
  - RFC 9113 whitespace validation toggle,
  - stream-reset and glitch rate-limit settings.
- `set_ext_type` is a local bitset helper for `user_recv_ext_types`.

## Control Flow
- `nghttp2_option_new` zero-initializes the whole struct via `calloc`, which means unset fields remain safe defaults until a mutator flips their mask bit.
- Each setter follows the same pattern:
  - OR the appropriate `NGHTTP2_OPT_*` flag into `opt_set_mask`,
  - write the provided value into the struct.
- `nghttp2_option_set_user_recv_extension_type` ignores types below `10`, preserving reserved core frame types.
- `nghttp2_option_set_builtin_recv_extension_type` switches only over recognized built-in extensions (`ALTSVC`, `ORIGIN`, `PRIORITY_UPDATE`) and silently ignores others.

## Dependencies
- Includes `nghttp2_option.h` and `nghttp2_session.h`.
- Uses public nghttp2 constants for option bits, frame types, and built-in extension masks.
- Uses libc `calloc`/`free` directly instead of `nghttp2_mem`, which matches options being setup objects rather than session-owned allocator-aware state.

## Integration Points
- Session creation code reads `opt_set_mask` to distinguish explicit user choices from zero-valued defaults.
- Receive-path extension dispatch depends on `user_recv_ext_types` and `builtin_recv_ext_types`.
- Rate-limit settings here pair with the `nghttp2_ratelim` module at session runtime.

## Risks
- Forgetting to set the mask bit in a new mutator would make the stored value invisible to consumers.
- The reserved-type guard in `set_user_recv_extension_type` is easy to miss and is part of the API contract.
- Because allocation uses raw libc functions, options do not inherit any custom memory allocator configuration the application might later give to sessions.

## Test/Build Signals
- Build coverage is straightforward because the mutators are direct symbol definitions used from public API glue.
- Useful tests include option round-tripping into session configuration, extension-type enablement, and validation that unset options do not override defaults.
