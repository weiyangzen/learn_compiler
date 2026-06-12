# Research: sources/gcc/gcc/config/epiphany/epiphany-modes.def

## Purpose
Declares Epiphany-specific machine modes and vector-mode alignment adjustments. It extends GCC's generated mode tables with custom condition-code modes and a small SIMD surface tailored to the target.

## Important APIs/Data Structures
- Custom CC modes: `CC_Z`, `CC_N_NE`, `CC_C_LTU`, `CC_C_GTU`, `CC_FP`, `CC_FP_EQ`, `CC_FP_ORD`, `CC_FP_UNEQ`, `CC_FP_GTE`.
- Vector mode declarations: integer vectors at 4 and 8 bytes and `V2SF`.
- `ADJUST_ALIGNMENT(..., epiphany_vect_align)` binds vector mode alignment to a target variable/configuration.

## Control Flow
This file is declarative. GCC's mode generator reads it to produce:
1. Enum values and mode tables.
2. Alignment metadata used by layout and vectorization code.
3. Mode identities consumed later by `epiphany.cc`, predicates, and scheduling attributes.

## Dependencies
- Consumed by GCC's `genmodes` infrastructure.
- Relies on the target providing `epiphany_vect_align`.
- The floating-point format reset block is intentionally disabled with `#if 0`.

## Integration Points
- `epiphany_select_cc_mode` and compare handling in `epiphany.cc` depend on these CC modes.
- Vector support hooks in `epiphany.cc` and layout overrides in `epiphany.h` assume these mode definitions exist.
- Machine descriptions and generated headers use the resulting mode enums.

## Risks
- Mode additions are ABI- and generator-sensitive; mismatches with `.md` files or hook logic will miscompile comparisons or vectors.
- Alignment tweaks interact with structure layout and vector legality checks.

## Test/Build Signals
- Build success depends on GCC mode generation and successful inclusion in generated headers.
- Useful coverage includes compare lowering for integer/FP branches and vector type/layout tests for `V8QI`, `V4HI`, `V2SI`, and `V2SF`.
