# Research: sources/gcc/fixincludes/tests/base/alloca.h

## Purpose
This fixture records the expected output of the HP-UX `hppa_hpux11_alloca` fix. It verifies that `sys/stdsyms.h` is included before the `_STDDEF_INCLUDED` check in `alloca.h`.

## Important APIs/Data Structures
- Guard macro under test: `HPPA_HPUX11_ALLOCA_CHECK`.
- Inserted dependency:
  `#include <sys/stdsyms.h>`
- Existing probe point: `#ifndef _STDDEF_INCLUDED`

## Control Flow
1. Under the test guard, the fixture first conditionally includes `sys/stdsyms.h` if `_SYS_STDSYMS_INCLUDED` is not already set.
2. It then preserves the original `_STDDEF_INCLUDED`-related content.
3. Outside the guard, the file is inactive.

## Dependencies
- Derived from `inclhack.def` rule `hppa_hpux11_alloca`.
- Depends on HP-UX header conventions involving `sys/stdsyms.h` and GCC’s replacement of `stddef.h`.

## Integration Points
- Serves as expected output in the regression suite for HP-UX-specific include-order repair.
- Connects directly to the rationale in `inclhack.def`: GCC’s own `stddef.h` replacement loses a vendor header dependency.

## Risks
- Header-order fixes are subtle; a misplaced injected include can change macro visibility for unrelated code.
- This fixture validates the injected prologue but not the whole HP-UX include graph.

## Test/Build Signals
- `HPPA_HPUX11_ALLOCA_CHECK` is the explicit test trigger.
- Presence of the `sys/stdsyms.h` include before `_STDDEF_INCLUDED` is the main expected-output signal.
- Generated preamble indicates it was produced by `fixincludes`.
