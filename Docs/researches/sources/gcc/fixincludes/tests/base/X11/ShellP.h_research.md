# Research: sources/gcc/fixincludes/tests/base/X11/ShellP.h

## Purpose
This fixture is the expected output of the `x11_class` fix for `X11/ShellP.h`. It verifies that a member named `class`, which conflicts with the C++ keyword, is conditionally renamed to `c_class` under C++.

## Important APIs/Data Structures
- Guard macro under test: `X11_CLASS_CHECK`.
- Data structure under inspection: anonymous `struct` with a field that is either `class` or `c_class`.
- Conditional rewrite:
  `#ifdef __cplusplus ... #else ... #endif`

## Control Flow
1. When the check macro is defined, the struct definition becomes visible.
2. In C++ mode, the field name is `c_class`.
3. In C mode, the original field name `class` is preserved.

## Dependencies
- Originates from `inclhack.def` rule `x11_class`.
- Depends on the `__cplusplus` preprocessor symbol.

## Integration Points
- Used by the regression suite as proof that keyword-collision fixes remain stable.
- Connected to other X11/Xm fixtures such as `BaseClassI.h` and `Traversal.h`, which address similar C++ keyword conflicts.

## Risks
- Renaming only under C++ preserves C ABI/source expectations but can still create mixed-language maintenance complexity.
- The fixture checks textual shape, not whether all downstream references are consistently adjusted beyond the targeted pattern.

## Test/Build Signals
- `X11_CLASS_CHECK` drives the fixture body.
- The presence of both `class` and `c_class` branches is the expected transformation signal.
- This file’s generated status confirms it belongs to the `fixincludes` regression corpus.
