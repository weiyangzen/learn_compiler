# Research: sources/gcc/gcc/libsarifreplay.h

## Purpose
`libsarifreplay.h` exposes the narrow public C ABI for replaying diagnostics stored in SARIF form. It is the boundary that non-C++ callers use to invoke the implementation in `libsarifreplay.cc`.

## Important APIs/data structures
- `struct replay_options` carries behavior switches:
  `m_echo_file`, `m_json_comments`, `m_verbose`, `m_debug_physical_locations`, and `m_diagnostics_colorize`.
- `sarif_replay_path(...)` is the only declared function. It takes the SARIF path, an output diagnostic manager, a control diagnostic manager, and the replay options.
- `LIBGDIAGNOSTICS_PARAM_MUST_BE_NON_NULL` annotations mark all four parameters as required.

## Control flow
This header itself has no runtime logic. Its role is to define the call contract: the caller configures `replay_options`, passes two diagnostic managers, and the implementation returns an integer status after attempting replay.

## Dependencies
- Includes `libgdiagnostics.h` for `diagnostic_manager` and `diagnostic_colorize`.
- Uses `extern "C"` guards so the ABI is stable for both C and C++ consumers.

## Integration points
- Directly couples SARIF replay to the `libgdiagnostics` manager model instead of exposing independent callbacks or streams.
- Serves as the installable/public face for the much larger C++ implementation file.

## Risks
- The API is intentionally minimal, which keeps ABI surface small but gives callers limited control over partial replay, streaming, or custom recovery.
- Any change to `replay_options` layout or semantics is ABI-sensitive for external consumers.
- The integer return type is less descriptive than a typed enum at the public boundary, so callers need out-of-band knowledge of status meanings.

## Test/build signals
- The non-null parameter annotations provide compile-time/static-analysis signals.
- Header-only build sensitivity is low; most failures will surface when linking against `libsarifreplay.cc`.
- The narrow API surface suggests testing should focus on option combinations and manager interactions rather than many entry points.
