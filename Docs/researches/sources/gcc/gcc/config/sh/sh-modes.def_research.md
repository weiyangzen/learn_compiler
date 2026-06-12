# Research: sources/gcc/gcc/config/sh/sh-modes.def

## Purpose
This mode-definition fragment extends GCC’s generated machine-mode tables for the SH port. It resets floating-point formats to match SH expectations and declares extra scalar and vector modes that the backend can use.

## Important APIs/Data Structures
- `RESET_FLOAT_FORMAT(SF, mips_single_format)` and `RESET_FLOAT_FORMAT(DF, mips_double_format)` reuse the MIPS quiet-bit conventions for SH single and double precision.
- `FLOAT_MODE(TF, 16, mips_quad_format)` introduces software IEEE quad precision.
- `VECTOR_MODE` and `VECTOR_MODES` declarations add SH vector integer and floating-point modes from small pairs up through `V16SF`.

## Control Flow
- This file is not executed directly; GCC’s mode-generation pipeline reads it and synthesizes enum values, mode tables, and helper metadata at build time.
- The order of declarations determines which modes exist for later machine descriptions and builtin support.

## Dependencies
- Depends on GCC’s mode-definition DSL and generator.
- Reuses floating-point format descriptors defined elsewhere, notably the MIPS-format objects.
- Must stay compatible with SH backend predicates and machine descriptions that assume these modes exist.

## Integration Points
- Consumed during compiler build to generate mode-related headers and tables.
- Enables SH backend code, builtins, and patterns to refer to TFmode and the declared vector modes.
- Influences frontend type lowering and RTL availability for vector operations.

## Risks
- The reuse of MIPS float-format descriptors is intentional but non-obvious; changing them without understanding SH’s quiet-bit conventions could corrupt FP semantics.
- Declaring large vector modes does not by itself guarantee instruction support, so backend predicates must keep unsupported modes from leaking into code generation.

## Test/Build Signals
- The immediate build signal is successful execution of GCC’s mode generators.
- Backend compile tests should ensure patterns and builtins that reference these modes are accepted and correctly gated.
- Floating-point and vector regression tests should validate both representation assumptions and mode availability.
