# Research: sources/cmake/Modules/TestBigEndian.cmake

## Purpose
Provides the deprecated `TEST_BIG_ENDIAN()` entrypoint for determining target byte order. It first prefers already-known `CMAKE_<LANG>_BYTE_ORDER` variables and falls back to a compile-and-inspect probe for older configurations.

## Important APIs/Data Structures
- `function(TEST_BIG_ENDIAN VARIABLE)`: public wrapper that returns `1` for big endian and `0` for little endian in the parent scope.
- `macro(__TEST_BIG_ENDIAN_LEGACY_IMPL VARIABLE)`: legacy implementation that caches `HAVE_<VARIABLE>`.
- `check_type_size()`: used to find a 16-bit integer type for the generated probe.
- `try_compile(... SOURCE_FROM_VAR ... COPY_FILE ...)`: builds a probe binary and copies it for post-build inspection.
- Cache/internal variables: `CMAKE_16BIT_TYPE`, `CMAKE_TEST_ENDIANNESS_STRINGS_LE`, `CMAKE_TEST_ENDIANNESS_STRINGS_BE`.

## Control Flow
- `TEST_BIG_ENDIAN` scans the enabled-language byte-order variables and returns immediately if any language already reports `BIG_ENDIAN` or `LITTLE_ENDIAN`.
- If no byte-order variable is available, it enters the legacy macro.
- The legacy path selects `C` or `CXX`, locates a 16-bit unsigned type, configures `TestEndianness.c.in`, and `try_compile`s it.
- On success it reads sentinel strings from the emitted binary to distinguish little vs big endian and handles universal-binary ambiguity on macOS by checking `CMAKE_SYSTEM_PROCESSOR`.
- On failure or no sentinel match it emits check failures and/or `SEND_ERROR`.

## Dependencies
- Includes `CheckTypeSize`.
- Reads `${CMAKE_ROOT}/Modules/TestEndianness.c.in`.
- Requires either `C` or `CXX` language to be enabled.
- Uses policy `CMP0159` so `file(STRINGS ... REGEX ...)` updates `CMAKE_MATCH_<n>`.

## Integration Points
- Intended for older modules or projects that still expect a `WORDS_BIGENDIAN`-style variable.
- Writes an internal cache result, so repeated calls are cheap once the probe succeeds.
- Its result is typically fed into configured headers or feature-selection logic.

## Risks
- The legacy path depends on filesystem artifacts in `${CMAKE_BINARY_DIR}${CMAKE_FILES_DIRECTORY}` and on string markers being preserved in the copied probe binary.
- Universal binaries can report both endiannesses; the heuristic falls back to host processor naming.
- Projects without C/CXX enabled get a hard failure.
- Modern code should use `CMAKE_<LANG>_BYTE_ORDER`; this module adds compatibility complexity.

## Test/Build Signals
- Emits `message(CHECK_START/CHECK_PASS/CHECK_FAIL)` progress for probe stages.
- A successful legacy probe leaves `Result of TEST_BIG_ENDIAN` in the internal cache.
- Build failures in `try_compile`, missing 16-bit types, or missing markers surface as configure-time errors.
