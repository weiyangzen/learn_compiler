# Research: sources/gcc/gcc/config/alpha/alpha-modes.def

## Purpose
Declares extra machine modes required by the Alpha backend beyond GCC's generic mode set.

## Important APIs/Data Structures
Defines `INT_MODE (OI, 32)` for a 256-bit integer mode, `FLOAT_MODE (TF, 16, ieee_quad_format)` for 128-bit floating point, and several vector modes through `VECTOR_MODES`/`VECTOR_MODE`.

## Control Flow
There is no runtime flow. The file is declarative input to GCC's machine-mode generation machinery.

## Dependencies
Depends on the mode-definition framework and on Alpha backend code that refers to `OImode`, `TFmode`, and the vector modes listed here.

## Integration Points
This file feeds GCC mode generation and is consumed by Alpha reload patterns, floating-point handling, and vector support in machine descriptions and backend C++ code.

## Risks
Mode definitions are foundational; mismatches with backend assumptions can cascade into reload, ABI, and codegen bugs. The `TF` comment also shows target options can reinterpret the floating-point format later.

## Test/Build Signals
Signals include successful mode generation, Alpha backend compilation, and codegen tests that exercise quad-float, wide integer reloads, and vector patterns using these modes.
