# Research: sources/gcc/gcc/m2/gm2-gcc/m2color.h

## Purpose
`m2color.h` is the C/C++ header for the GM2 colorization bridge. It provides external declarations for color escape and quote helpers plus the standard GM2 lifecycle hooks.

## Important APIs/Data Structures
- `m2color_colorize_start`, `m2color_colorize_stop`, `m2color_open_quote`, `m2color_close_quote`.
- `_M2_m2color_init`, `_M2_m2color_finish`.
- Uses the common `EXTERN` pattern to select `extern "C"` under C++.

## Control Flow
No implementation exists in the header. The declared usage pattern is simple wrapper invocation around GCC diagnostic formatting.

## Dependencies
- Assumes `bool` is already available to the translation unit.
- Coupled directly to `m2color.cc` and GCC diagnostic color APIs.

## Integration Points
- Included by bridge code and possibly runtime-generated C stubs that need diagnostic color helpers.
- Exposes lifecycle symbols for consistency with other GM2 modules.

## Risks
- The header does not include `<stdbool.h>`, so include-order assumptions matter.
- ABI drift between header and implementation would affect all diagnostic bridge users.

## Test/Build Signals
- Main signal is successful compilation and linkage of bridge files using color helpers.
- Runtime verification comes from emitted diagnostics rather than local logic.
