# Research: sources/flex/src/skeletons.c

## Purpose
This file embeds and selects language-specific skeletons used as the template for generated scanners. It abstracts backend choice, exposes skeleton properties, and streams skeleton sections into the final output.

## Important APIs/Data Structures
- Embedded backend arrays:
  - `cpp_skel`
  - `c99_skel`
  - `go_skel`
- Backend descriptors:
  - `struct flex_backend_t`
  - `backends[]`
  - `backend`
- Public helpers:
  - `backend_by_name`
  - `is_default_backend`
  - `suffix`
  - `skel_property`
  - `skelout`
- Internal helper:
  - `boneseeker`

## Control Flow
1. Generated headers from `mkskel.sh` are compiled into constant string arrays.
2. `backend_by_name()` selects the active backend, including shorthand aliases `nr` and `r`, then derives control properties such as backend name, prefix, trace regexp, and line-template support.
3. `skel_property()` scans the skeleton prolog for single-line `m4_define(...)` properties and returns string values.
4. `skelout()` streams the active skeleton until the next `%%` breakpoint, optionally echoing breakpoint comments for debug output.
5. `suffix()` chooses the generated output suffix from either legacy C/C++ behavior or backend properties.

## Dependencies
- Includes `flexdef.h` and `tables.h`.
- Includes generated backend headers `cpp-flex.h`, `c99-flex.h`, and `go-flex.h`.
- Uses regex initialization in `regex.c` and shared configuration in `ctrl`/`env`.

## Integration Points
- `main.c` relies on `skelout()` to interleave generated data into skeleton breakpoints.
- Backend property strings drive output naming, line tracing, and emitted API conventions.
- `mkskel.sh` and skeleton `.skl` files are upstream build-time inputs to the arrays compiled here.

## Risks
- `skel_property()` is intentionally simple and only supports single-line property definitions, so backend skeleton authors must follow that convention precisely.
- Backend switching mutates several global control fields at once; partial updates would create mismatched generated code.
- The file mixes build-generated assets with runtime parsing of those assets, so debugging backend issues requires understanding both stages.

## Test/Build Signals
- Tests for non-default emit modes, C++ generation, reentrant output variants, and `%option emit=...` all depend on this file.
- Build failures in generated `*-flex.h` includes or missing backend properties are strong signals for this component and `mkskel.sh`.
