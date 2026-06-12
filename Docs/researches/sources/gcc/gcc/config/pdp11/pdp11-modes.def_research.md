# Research: sources/gcc/gcc/config/pdp11/pdp11-modes.def

## Purpose
This mode-definition fragment customizes GCC’s machine modes for the PDP-11 by introducing a target-specific condition-code mode and replacing the default SF/DF floating formats with PDP-11/VAX-ordered encodings.

## Important APIs/Data Structures
- `CC_MODE (CCNZ)`: defines a condition-code mode where N/Z are meaningful and V may not be.
- `RESET_FLOAT_FORMAT (SF, pdp11_f_format)` and `RESET_FLOAT_FORMAT (DF, pdp11_d_format)`: bind float modes to backend-provided `real_format` descriptors.

## Control Flow
- GCC mode generation ingests this file when building mode tables.
- Later backend code, especially `pdp11_cc_mode` and float constant handling, relies on the existence of `CCNZmode`, `pdp11_f_format`, and `pdp11_d_format`.

## Dependencies
- Depends on `pdp11.cc` for the concrete `real_format` objects.
- Used by generic GCC mode-generation infrastructure.

## Integration Points
- Enables compare/branch logic to distinguish “full CC” from “NZ-only” side effects.
- Ensures front-end constants, RTL constants, and assembly emission all use the PDP-11 float encoding.

## Risks
- If these mode definitions diverge from `pdp11.cc` behavior, float constants or CC-based optimizations will miscompile.
- The comment highlights semantic differences in V-bit validity, so optimizers must respect `CCNZmode`.

## Test/Build Signals
- Mode generation at build time is the first signal.
- Float constant tests and conditional-branch tests that rely on compare elimination or side-effect compares are the runtime signals.
