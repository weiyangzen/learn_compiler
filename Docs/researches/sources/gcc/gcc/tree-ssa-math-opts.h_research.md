# Research: sources/gcc/gcc/tree-ssa-math-opts.h

## Purpose
This header is the minimal public interface for math-optimization helpers implemented in `tree-ssa-math-opts.cc`. In the current snapshot it exposes only one service, `powi_as_mults`, which lets callers expand an integer-power operation into an SSA/GIMPLE multiplication sequence at a chosen insertion point.

## Important APIs/Data Structures
- Exported API:
  - `tree powi_as_mults (gimple_stmt_iterator *, location_t, tree, HOST_WIDE_INT);`
- Important parameter roles:
  - `gimple_stmt_iterator *`: insertion location for synthesized GIMPLE assignments.
  - `location_t`: source location propagated to generated statements.
  - `tree`: base operand whose type also drives the generated result type.
  - `HOST_WIDE_INT`: signed integer exponent, including negative exponents.
- The header intentionally defines no new structs or classes; it acts as a narrow declaration surface.

## Control Flow
1. A caller includes this header when it wants to replace a power operation with explicit multiplies.
2. The caller supplies a GIMPLE iterator and source location so the implementation can insert statements immediately before the current position.
3. `powi_as_mults` returns either a constant `1`, a multiplication tree rooted in newly created SSA temporaries, or a reciprocal of that tree for negative exponents.
4. The caller is responsible for integrating the returned `tree` into a larger statement replacement sequence and for any subsequent SSA update work required by the surrounding pass.

## Dependencies
- Depends on GCC core types already being visible, especially `tree`, `gimple_stmt_iterator`, `location_t`, and `HOST_WIDE_INT`.
- Its include guard `GCC_TREE_SSA_MATH_OPTS_H` prevents duplicate declaration conflicts.
- The declaration couples external users to the implementation file’s GIMPLE-building conventions without exposing internal helper details.

## Integration Points
- Serves as the bridge from other middle-end code into the pow-expansion logic implemented in `tree-ssa-math-opts.cc`.
- Supports SSA-rewriting passes that need explicit multiplication chains rather than library or builtin power calls.
- Keeps the rest of the math-opts implementation private; only `powi_as_mults` is intended for cross-file reuse.

## Risks
- The interface is thin and undocumented beyond the signature, so misuse is possible if a caller does not understand the iterator insertion semantics or the negative-exponent behavior.
- Because the helper returns synthesized SSA trees rather than a complete replacement statement, callers must preserve SSA/update invariants themselves.
- Any future implementation change to statement insertion order, temporary naming, or required preconditions would affect external callers without the header signaling those invariants.

## Test/Build Signals
- Build signal is straightforward: consumers must compile with the right GCC internal type declarations in scope, or this prototype will fail to type-check.
- Functional signal comes indirectly from passes that call `powi_as_mults`; if multiplication expansion or negative-exponent reciprocation breaks, those passes will miscompile or fail SSA verification.
- The narrow API surface is a stability signal: only one exported helper currently needs cross-file compatibility maintenance.
