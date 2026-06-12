# Research: sources/gcc/gcc/ginclude/varargs.h

## Purpose
This header exists only to reject use of the obsolete `<varargs.h>` interface. GCC no longer implements that API and directs callers to migrate to `<stdarg.h>`.

## Important APIs/Data Structures
- Two unconditional `#error` directives explaining that `<varargs.h>` is unsupported and that code should use `<stdarg.h>` instead.

## Control Flow
There is no runtime behavior. Any translation unit that includes this header fails during preprocessing/compilation.

## Dependencies
The file is self-contained and has no includes.

## Integration Points
Its integration role is negative rather than positive: it enforces removal of legacy code paths and funnels users onto the supported variadic interface in `stdarg.h`.

## Risks
Any remaining source that still includes `<varargs.h>` will stop compiling immediately. That is intentional, but it means old third-party code cannot be built without modification.

## Test/Build Signals
The build signal is immediate and explicit: inclusion triggers a compile error. No runtime tests apply.
