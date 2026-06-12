# Research: sources/gcc/gcc/config/darwin-f.cc

## Purpose
Supplies no-op Fortran-side definitions for Darwin include-registration hooks that are declared in `darwin.h`. This prevents link failures when `incpath.o` is shared between GCC and gfortran even though Fortran does not need Objective-C runtime headers or framework include setup.

## Important APIs/Data Structures
- `darwin_register_objc_includes(const char *, const char *, int)`: empty stub.
- `darwin_register_frameworks(const char *, const char *, int)`: empty stub.

## Control Flow
There is no meaningful runtime logic. Both exported functions accept the Darwin hook signatures and immediately return without side effects.

## Dependencies
- Only `ansidecl.h` is included so `ATTRIBUTE_UNUSED` can suppress warnings.
- The signatures must stay compatible with the declarations and hook macros in `darwin.h`.

## Integration Points
- Satisfies `TARGET_EXTRA_PRE_INCLUDES` and `TARGET_EXTRA_INCLUDES` when the Fortran front end links common include-path support.
- Acts as the Fortran counterpart to the real C-family implementations in `darwin-c.cc`.

## Risks
- The design intentionally does nothing; if Fortran ever needs Darwin framework semantics, this file would silently under-provide them until extended.
- Signature drift relative to `darwin.h` would show up as compile or link issues.

## Test/Build Signals
- Primary signal is successful linking of Darwin Fortran front ends without pulling in C-family-specific include code.
- No standalone tests or emitted behavior exist beyond “hook present and harmless.”
