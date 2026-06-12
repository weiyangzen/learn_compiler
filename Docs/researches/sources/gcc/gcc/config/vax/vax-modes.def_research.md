# Research: sources/gcc/gcc/config/vax/vax-modes.def

## Purpose
This mode-definition fragment augments GCC's generated machine-mode tables for VAX by selecting VAX floating-point formats and introducing narrower condition-code modes.

## Important APIs/data structures
- `RESET_FLOAT_FORMAT (SF, vax_f_format)`
- `RESET_FLOAT_FORMAT (DF, vax_d_format)`
- Condition-code modes: `CC_MODE (CCN)`, `CC_MODE (CCNZ)`, and `CC_MODE (CCZ)`

## Control flow
- The file is consumed by GCC's mode-generation machinery rather than compiled as standalone code.
- Floating-point resets replace generic mode-format associations with VAX-specific F and D formats.
- The `CC_*` mode declarations generate extra enum values and mode metadata used by `vax_select_cc_mode` and `vax_cc_modes_compatible` in `vax.cc`.

## Dependencies
- Depends on GCC's `.def`-file processing conventions and the existence of `vax_f_format` and `vax_d_format`.
- Used by backend code in `vax.cc` and condition-mode macros in `vax.h`.

## Integration points
- Directly supports the target hook logic that chooses CC modes for comparisons and arithmetic.
- The floating-point format resets align generated mode tables with `vax_option_override`, which can further switch DF handling to G format.

## Risks
- Because this file feeds code generation indirectly, syntax or semantic mistakes can produce confusing generated-mode failures rather than simple local errors.
- Condition-code mode changes must stay aligned with actual instruction semantics or branch optimization becomes unsound.

## Test/build signals
- Mode-generation failures should appear during the GCC build if the `.def` syntax or referenced format symbols are wrong.
- Backend verification should include compare/branch code generation and floating-point constant handling for VAX-specific formats.
