# Research: sources/gcc/gcc/diagnostic-highlight-colors.h

## Purpose
`diagnostic-highlight-colors.h` declares symbolic color roles for diagnostic highlighting so GCC can present semantically paired values with consistent contrasting colors across messages and source underlines.

## Important APIs/data structures
- Namespace `highlight_colors` contains four exported symbolic color names:
  - `expected`
  - `actual`
  - `lhs`
  - `rhs`
- The file is purely declarative; the strings themselves are defined elsewhere.

## Control flow
- There is no runtime logic in this header.
- Its design intent is still clear from the comment example: diagnostics can refer to semantic roles rather than hard-coded color names, letting sinks or themes apply a coherent palette.

## Dependencies
- No includes beyond include guards.
- The file assumes downstream code and definitions will supply actual string values and interpret them in output sinks.

## Integration points
- Diagnostic rendering code can use these symbolic names both in prose fragments and in source-range highlighting to keep "expected vs actual" and "lhs vs rhs" visually aligned.
- The header decouples semantic meaning from concrete style decisions.

## Risks
- Because this file only declares names, consistency depends on all rendering code using these roles rather than inventing ad hoc color identifiers.
- If a sink does not recognize or map the symbolic names coherently, the intended contrast can be lost.

## Test/build signals
- The main build signal is linkage: the four extern string constants must be defined somewhere else.
- There are no tests or runtime checks in the header itself.
