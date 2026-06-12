# Research: sources/gcc/gcc/ginclude/stdcountof.h

## Purpose
This very small header implements the draft C2Y `<stdcountof.h>` interface by exposing the `countof` spelling for the `_Countof` operator.

## Important APIs/Data Structures
- Macro `countof` mapped directly to `_Countof`.
- Include guard `_STDCOUNTOF_H`.

## Control Flow
There is no runtime or macro branching logic beyond the include guard. The file simply installs the alias.

## Dependencies
It assumes the compiler understands the `_Countof` operator. There are no includes and no additional feature tests.

## Integration Points
This is an installed standard header surface for user code. Within GCC it is effectively a syntax adapter that exposes a future-standard spelling on top of compiler support.

## Risks
Because the standard is still new and the file is intentionally minimal, compatibility depends entirely on frontend support for `_Countof`. Any mismatch between parser support and header installation would produce immediate compile failures.

## Test/Build Signals
A compile-only test that includes the header and applies `countof` to arrays is the main signal. There is no runtime behavior in the header itself.
