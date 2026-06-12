# Research: sources/gcc/gcc/config/pa/pa-modes.def

## Purpose
This mode-definition fragment customizes GCC machine modes for HPPA. It resets single and double floating formats to the PA-RISC/MIPS-style reversed quiet-bit representation, adds quad software floating point, defines a dedicated floating-comparison condition-code mode, and introduces a 32-bit overflow-checking integer mode.

## Important APIs/data structures
- `RESET_FLOAT_FORMAT (SF, mips_single_format)` and `RESET_FLOAT_FORMAT (DF, mips_double_format)`.
- `FLOAT_MODE (TF, 16, mips_quad_format)`.
- `CC_MODE (CCFP)`.
- `INT_MODE (OI, 32)`.

## Control flow
The file is declarative and consumed by GCC's mode-generation process. It changes how the compiler represents PA floating values and condition codes before backend code generation uses those modes.

## Dependencies
- Depends on GCC's mode-definition machinery and the named floating formats.
- Must match expectations in the PA backend machine description and instruction semantics.

## Integration points
- The resulting modes are used by PA RTL patterns and compare logic elsewhere in the backend.
- `CCFP` specifically supports HPPA floating comparisons producing a distinct condition-code mode.

## Risks
- Mode-definition drift is low-visibility but high-impact: backend patterns may compile while silently assuming different FP encodings or condition-code behavior.
- The comment explicitly notes the reversed quiet bit, so format changes must preserve that PA architectural quirk.

## Test/build signals
- Signals include successful mode generation and correct floating-point compare/codegen behavior.
- Regression tests should cover NaN handling, TFmode software operations, and overflow-checking paths that use `OImode`.
