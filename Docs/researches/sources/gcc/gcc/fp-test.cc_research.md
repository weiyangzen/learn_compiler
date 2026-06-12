# Research: sources/gcc/gcc/fp-test.cc

## Purpose

This file is a link-oriented portability probe for floating-point support. It exercises arithmetic, comparisons, conversions, GCC floating-point comparison builtins, and common libm entry points so that a port can detect missing floating-point runtime operations through link failures rather than through a formal test harness.

## Important APIs/Data Structures

- Explicit `extern double ...` declarations for libm-style routines such as `acos`, `atan2`, `frexp`, `pow`, and `fmod`.
- GCC builtins `__builtin_isgreater`, `__builtin_isgreaterequal`, `__builtin_isless`, `__builtin_islessequal`, `__builtin_islessgreater`, and `__builtin_isunordered`.
- Global `volatile` variables across integer and floating-point widths:
  - scalar integer sinks and sources: `sc`, `uc`, `ss`, `us`, `si`, `ui`, `sl`, `ul`
  - floating-point values: `f1..f3`, `d1..d3`, `D1..D3`
- `volatile` is the key data-shaping device; it discourages optimization from deleting the operations the file is meant to force into the final link.

## Control Flow

`main` is a straight-line sequence with no branching:

1. Exercise unary, binary, and compound-assignment operations on `float`.
2. Exercise relational operators and ordered/unordered comparison builtins on `float`.
3. Exercise conversions between `float` and integer, `double`, and `long double`.
4. Repeat the same pattern for `double`.
5. Repeat the same pattern for `long double`.
6. Call a broad set of transcendental and utility math routines using `double`.
7. Return `0`.

The structure is intentionally repetitive because its goal is coverage of code generation and symbol resolution, not abstraction.

## Dependencies

- GCC or G++ frontend support for the floating-point builtins used in comparisons.
- A target runtime and libraries that provide the emitted floating-point helper routines and libm symbols.
- Correct lowering of floating-point conversions among integer, `float`, `double`, and `long double`.

## Integration Points

- Used manually during porting to validate that the target toolchain and runtime expose the expected floating-point operations.
- Connects frontend parsing, middle-end lowering, backend code generation, and final link resolution in one small program.
- Helps identify whether missing support lies in compiler-generated helper routines, runtime libraries, or math library integration.

## Risks

- It is not a semantic correctness test; successful linking does not prove mathematically correct implementation.
- The file is biased toward `double` for library-call coverage, so it does not directly probe `float`/`long double` libm variants.
- Because it is optimization-resistant rather than optimization-proof, unusual compiler behavior could still elide some operations in aggressive configurations.
- The manual `extern` declarations intentionally avoid `<math.h>` and therefore do not validate header integration, overloads, or prototype hygiene.

## Test/Build Signals

- Primary signal: successful compile and link on a target port.
- Failure mode: unresolved symbols at link time identifying missing floating-point helpers or math functions.
- The source comment describes its expected use as a porting aid rather than as part of an automated selftest suite.
