# Research: sources/gcc/fixincludes/tests/base/Xm/BaseClassI.h

## Purpose
This fixture captures the expected output of the `x11_class_usage` fix. It ensures a function parameter originally named `class` is renamed to `c_class` to avoid a C++ keyword collision.

## Important APIs/Data Structures
- Guard macro under test: `X11_CLASS_USAGE_CHECK`.
- Affected declaration: `extern mumble (int c_class);`
- The fix is a targeted parameter-name rewrite rather than a broader wrapper.

## Control Flow
1. When the check macro is enabled, the adjusted declaration becomes visible.
2. The transformed parameter name is already the post-fix form; there is no C/C++ branch in this fixture.

## Dependencies
- Derived from `inclhack.def` rule `x11_class_usage`.
- Related semantically to `X11/ShellP.h`, which handles the same reserved-word family.

## Integration Points
- Functions as a regression fixture for `fixincludes`.
- Demonstrates that simple identifier rewrites can be encoded without full-structure replacement.

## Risks
- This fix assumes renaming the declaration-site identifier is sufficient for the problematic header pattern.
- Since the fixture shows only the fixed result, it does not document whether corresponding definitions were also problematic.

## Test/Build Signals
- `X11_CLASS_USAGE_CHECK` is the regression switch.
- The appearance of `c_class` in place of `class` is the expected signal.
- The fixed-header preamble indicates successful transformation by `fixincludes`.
