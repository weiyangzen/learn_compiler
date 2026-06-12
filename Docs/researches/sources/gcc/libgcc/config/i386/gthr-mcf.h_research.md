# Research: sources/gcc/libgcc/config/i386/gthr-mcf.h

## Purpose
Selects the external mcfgthread-based GCC thread backend on supported x86 targets, choosing one header for libobjc and another for generic GCC runtimes.

## Important APIs/Data Structures
- `<mcfgthread/gthr_libobjc.h>` is used for `_LIBOBJC`.
- `<mcfgthread/gthr.h>` is used otherwise.

## Control Flow
There is no runtime logic; preprocessing chooses one external backend header based on the active consumer.

## Dependencies
Depends on the external mcfgthread package exposing the expected headers and interfaces.

## Integration Points
This is a backend-selection shim that lets GCC reuse an out-of-tree thread implementation instead of maintaining another in-tree backend.

## Risks
The main risk is external dependency drift or missing headers.

## Test/Build Signals
Build signal is successful inclusion of the chosen mcfgthread header. Runtime signal is delegated to that external backend.
