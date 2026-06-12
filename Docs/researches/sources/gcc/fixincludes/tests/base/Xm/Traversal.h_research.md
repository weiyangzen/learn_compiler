# Research: sources/gcc/fixincludes/tests/base/Xm/Traversal.h

## Purpose
This fixture is the expected output for the `x11_new` fix. It verifies that the reserved C++ keyword `new` is conditionally or directly rewritten to `c_new` in `Xm/Traversal.h`.

## Important APIs/Data Structures
- Guard macro under test: `X11_NEW_CHECK`.
- Affected structure: `struct wedge` with `Widget old, new/c_new`.
- Affected declaration: `extern Wedged( Widget c_new, Widget old );`

## Control Flow
1. Under the test guard, the struct and declaration are emitted.
2. The struct uses `#ifdef __cplusplus` to rename the field only in C++ mode.
3. The function declaration uses the safe name `c_new` directly in the fixed output.

## Dependencies
- Originates from `inclhack.def` rule `x11_new`.
- Depends on `__cplusplus` for the field-level conditional branch.

## Integration Points
- Part of the X11/Xm reserved-keyword regression set alongside `ShellP.h` and `BaseClassI.h`.
- Validates a sed-based transformation rather than a simple format substitution.

## Risks
- Mixed treatment of the struct field and function parameter reflects the specific original patterns and can be surprising if read out of context.
- The fixture only proves the transformed text, not whether every downstream keyword conflict in the broader library is covered.

## Test/Build Signals
- `X11_NEW_CHECK` activates the body.
- Presence of `c_new` in both struct/function contexts is the expected fix signal.
- The generated preamble identifies this as a regression artifact.
