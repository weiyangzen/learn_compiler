# Research: sources/gcc/gcc/config/arm/arm_vfp_builtins.def

## Purpose
This file declares ARM VFP-only builtin definitions for cases where VFP is enabled but NEON is not. It is a narrower companion to `arm_neon_builtins.def`, focused mostly on scalar or limited FP16 operations that share the same generation scheme.

## Important APIs/data structures
- Uses the same macro protocol as the NEON builtin list: `VAR1`, `VAR2`, `TERNOP`, `BINOP`, and `UNOP`.
- Entries are concentrated around FP16 arithmetic and conversion operations such as `vabs`, `vcvths`, `vcvthu`, `vcvt*hs`, `vrnd*`, `vsqrt`, `vmaxnm`, `vminnm`, `vfma`, and `vfms`.
- Mode markers are compact here, mainly `hf` and `si`.

## Control flow
There is no runtime control flow. A consuming source defines the expansion macros, includes this file, and receives builtin declarations or metadata entries for the VFP-only builtin surface.

## Dependencies
- Depends on the same inclusion-time macro contract used by the NEON builtin file.
- Relies on VFP/FP16 mode naming and ARM backend builtin generation rules.
- Explicitly assumes the same structural consumers as `arm_neon_builtins.def`.

## Integration points
- Extends the ARM intrinsic surface for targets that expose VFP instructions without full NEON.
- Lets the backend reuse the same builtin-generation framework while keeping VFP-only availability separate from the larger NEON table.

## Risks
- Because this is a small parallel definition file, drift from `arm_neon_builtins.def` conventions is a maintenance risk.
- Availability bugs are likely if a builtin belongs in both NEON and VFP contexts but is listed in only one place.
- FP16 conversion naming is dense and easy to mis-specify.

## Test/build signals
- Backend compilation verifies macro compatibility and mode spelling.
- Targeted intrinsic tests for VFP-without-NEON configurations are the main behavioral check.
- Any generated builtin table changes should be reviewed for availability gating and consistency with the NEON list.
