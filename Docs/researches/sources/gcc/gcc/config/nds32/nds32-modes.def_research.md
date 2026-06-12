# Research: sources/gcc/gcc/config/nds32/nds32-modes.def

## Purpose
This file declares extra machine modes for the NDS32 target, specifically integer vector modes that the backend can use for vector operations and vector-form intrinsics.

## Important APIs/Data Structures
- `VECTOR_MODES (INT, 4)`: introduces 4-byte total-size integer vector modes, documented in the file comment as `V4QI` and `V2HI`.
- `VECTOR_MODES (INT, 8)`: introduces 8-byte total-size integer vector modes, documented as `V8QI`, `V4HI`, and `V2SI`.

## Control Flow
- There is no runtime control flow in this file.
- Its effect is declarative: when GCC's mode-generation machinery reads this definition file, it adds the listed vector modes to the target's machine-mode set.
- Downstream backend code can then branch on `VECTOR_MODE_P(mode)` and use the resulting mode set in operand predicates, builtin lowering, and move/unaligned-access helpers.

## Dependencies
- GCC's mode-definition generation infrastructure, which consumes `.def` files like this at build time.
- NDS32 backend code that expects these vector modes to exist, such as intrinsic argument legalization and vector move handling.

## Integration Points
- The file is a build-time input to GCC's generated machine-mode tables rather than a compiled runtime module.
- It integrates directly with NDS32 intrinsic and memory-manipulation code that contains explicit vector-mode handling, including scalar-to-`CONST_VECTOR` conversion and vector unaligned load/store support.
- The chosen modes reflect the vector widths that NDS32 backend code is prepared to lower.

## Risks
- Because the file is purely declarative, the main risk is mismatch: if backend code assumes additional vector modes or stops supporting one of these modes, errors will surface elsewhere rather than here.
- Adding or removing modes here can have broad consequences for pattern availability, builtin semantics, and mode iteration logic in generated GCC tables.

## Test/Build Signals
- Build-time generation is the main signal: invalid mode declarations should fail during GCC's mode-generation step rather than at runtime.
- Runtime confidence depends on backend tests that exercise vector intrinsics, vector moves, and unaligned vector access paths using the declared modes.
- The file itself has no assertions or diagnostics.
