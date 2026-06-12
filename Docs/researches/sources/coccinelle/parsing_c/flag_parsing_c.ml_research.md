# Research: sources/coccinelle/parsing_c/flag_parsing_c.ml
## Purpose
Centralizes mutable global configuration for parsing, preprocessing, CFG generation, debugging, integer-literal sizing, caching, and unparsing style.

## Important APIs/data structures
- Nearly all exports are `ref` cells controlling paths, verbosity, debug flags, feature toggles, include/macro options, and formatting behavior.
- `set_int_bits` and `set_long_bits` compute decimal threshold strings for integer-constant classification without a big-integer dependency.
- `spacing`, `indent`, `set_linux_spacing`, and `set_smpl_spacing` define unparsing-style controls.

## Control flow
- Initialization computes default macro-file paths from `YACFE_HOME` or a fallback path.
- Most of the file is configuration declaration; the main logic is in decimal power-of-two computation for integer thresholds and small helpers like `add`.
- Setter functions update shared global state that other modules read dynamically.

## Dependencies
- Uses `Sys`, `Filename`, `Str`, and `Stdcompat.String`.
- Is read by many sibling modules including CFG, compare, CPP, and include handling.

## Integration points
- Supplies global knobs for parser behavior, message filtering, include/ifdef strategies, loop/goto CFG simplification, comment preservation, and cache control.
- Paths `std_h` and `common_h` are used to locate built-in macro definition files.

## Risks
- The module is entirely global mutable state, so sequencing matters and concurrent use is unsafe.
- The hard-coded fallback path is environment-specific and may be wrong outside the original setup.
- Feature toggles can substantially change parse/CFG behavior, making bugs configuration-sensitive.

## Test/build signals
- The paired `.mli` makes the configuration surface explicit and compile-checked.
- Many flags exist specifically for diagnostics, suggesting this module is exercised heavily during manual parser debugging and corpus runs.
