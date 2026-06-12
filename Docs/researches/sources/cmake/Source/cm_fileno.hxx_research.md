# Research: sources/cmake/Source/cm_fileno.hxx

## Purpose
Declares a portable wrapper for obtaining a file descriptor from a `FILE*`.

## Important APIs/Data Structures
- `int cm_fileno(FILE* f);`

## Control Flow
No runtime flow exists in the header; it simply exposes the wrapper function.

## Dependencies
- `<cstdio>` for `FILE`.

## Integration Points
Consumers include this header instead of calling `fileno` directly so that platform-specific setup remains isolated in the implementation file.

## Risks
The wrapper does not communicate ownership or validity rules beyond the raw `FILE*`, so incorrect inputs remain the caller’s responsibility.

## Test/Build Signals
Indirect coverage comes from compilation on platforms with different `fileno` declaration requirements.
