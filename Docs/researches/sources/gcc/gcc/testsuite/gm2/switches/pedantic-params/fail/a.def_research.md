# Research: sources/gcc/gcc/testsuite/gm2/switches/pedantic-params/fail/a.def

## Purpose
This negative `pedantic-params` test declares grouped formal parameters in a style that the pedantic parameter rules are expected to reject or specially scrutinize.

## Important APIs/Data Structures
- Module `a` with `EXPORT QUALIFIED foo`.
- Procedure `foo (x, y, z: CARDINAL; i, j: INTEGER)`.
- No imports or data structures.

## Control Flow
- No runtime behavior exists.
- The front end parses grouped parameter names and applies pedantic parameter checks during signature validation.

## Dependencies
- Depends on GNU Modula-2 dialect checking for formal parameter syntax.
- Used only by the `pedantic-params` harness.

## Integration Points
- Serves as a deliberately borderline signature for compiler diagnostics.
- Contrasts with the passing `Strings*.def` files that use many legal `ARRAY OF CHAR` parameter patterns.

## Risks
- The exact failure criterion is external, so a reader can misinterpret the grouped parameters as universally invalid rather than invalid under the tested pedantic mode.
- Signature parsing regressions could change diagnostic location or acceptance behavior.

## Test/Build Signals
- Directory `pedantic-params/fail` marks this as an expected compile-time failure case.
- The source is intentionally interface-only, so diagnostics are the whole signal.
