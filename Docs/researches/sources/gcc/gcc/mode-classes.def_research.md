# Research: sources/gcc/gcc/mode-classes.def

## Purpose
Defines the top-level machine-mode class list used by GCC for classification of scalar, complex, vector, fixed-point, decimal-float, and opaque modes.

## Important APIs/data structures
- Macro `MODE_CLASSES` expands into repeated `DEF_MODE_CLASS(...)` entries.
- Classes include `MODE_RANDOM`, `MODE_CC`, `MODE_INT`, `MODE_FLOAT`, `MODE_DECIMAL_FLOAT`, `MODE_COMPLEX_INT`, `MODE_VECTOR_INT`, `MODE_VECTOR_FLOAT`, `MODE_OPAQUE`, and related fixed-point/vector fixed-point categories.

## Control flow
- No runtime flow.
- This file is meant to be macro-included by other code, notably `machmode.h`, which redefines `DEF_MODE_CLASS` to build an enum.

## Dependencies
- Consumed by mode-related generators and headers, especially `machmode.h`.

## Integration points
- Supplies the class taxonomy that predicates such as `GET_MODE_CLASS`, `FLOAT_MODE_P`, and `VECTOR_MODE_P` depend on.
- Also constrains legal `CLASS` arguments in `machmode.def`.

## Risks
- Ordering and membership changes would affect generated enums and many classifier macros.
- Because the file is pure macro data, misuse or duplicate inclusion patterns can be hard to debug.

## Test/build signals
- Strong signal is successful regeneration and compilation of mode-related code.
- Runtime validation is indirect through correct mode classification across the compiler.
