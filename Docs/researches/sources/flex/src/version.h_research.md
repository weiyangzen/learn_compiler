# Research: sources/flex/src/version.h

## Purpose
This header maps the build-system `VERSION` macro into the flex-specific name `FLEX_VERSION` used by the generator source.

## Important APIs/Data Structures
- Single macro definition:
  - `#define FLEX_VERSION VERSION`

## Control Flow
1. Build configuration provides `VERSION`.
2. Source files include this header and refer to `FLEX_VERSION` instead of the raw build macro.
3. `main.c` stores the value in `flex_version` and uses it in generated output and table headers.

## Dependencies
- Depends on `VERSION` being defined by the build system or included configuration headers before use.

## Integration Points
- Included by `main.c`.
- Indirectly affects external table headers and user-visible version reporting.

## Risks
- Extremely small file, but if `VERSION` is missing or malformed the failure surfaces downstream in compiled code or output metadata.

## Test/Build Signals
- `--version` behavior and serialized table metadata are the user-visible signals.
- Build configuration tests are the primary assurance for this file.
