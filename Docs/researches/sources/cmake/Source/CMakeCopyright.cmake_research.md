# Research: sources/cmake/Source/CMakeCopyright.cmake

## Purpose
Extracts and validates the canonical copyright line from `LICENSE.rst` so the rest of the build can reuse a normalized copyright string.

## Important APIs/Data Structures
- `CMake_LICENSE_FILE` points to `${CMake_SOURCE_DIR}/LICENSE.rst`.
- `file(STRINGS ... LIMIT_COUNT 1 REGEX "^Copyright ")` reads the first matching line.
- Regex validation captures the static prefix and the word `Contributors`.
- Output variable: `CMake_COPYRIGHT_LINE`.

## Control Flow
- Reads the first copyright-looking line from the license file.
- Validates it against a strict expected pattern using backtick/underline RST markup.
- On match, reconstructs a cleaned copyright string from regex captures.
- Otherwise, stops configuration with `FATAL_ERROR`.

## Dependencies
- Requires `LICENSE.rst` to exist and follow the expected first-line copyright format.

## Integration Points
- Likely consumed by packaging, generated resources, or version metadata that need a single copyright string.

## Risks
- The regex is intentionally strict, so innocent formatting changes in `LICENSE.rst` can break configure.
- It validates only one specific license-file presentation pattern.

## Test/Build Signals
- A mismatched or missing copyright line produces a configure-time `FATAL_ERROR`.
- Success leaves `CMake_COPYRIGHT_LINE` defined for downstream use.
