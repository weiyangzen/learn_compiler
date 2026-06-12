# Research: sources/gcc/gcc/config/tm-dwarf2.h

## Purpose
This header is a tiny configuration fragment that forces DWARF2 debugging support on and makes it the preferred default debugging format.

## Important APIs/Data Structures
- `DWARF2_DEBUGGING_INFO` is set to `1`, enabling DWARF2 support.
- `PREFERRED_DEBUGGING_TYPE` is undefined and reset to `DWARF2_DEBUG`.
- No functions or data structures are declared; the header exists purely as a compile-time policy switch.

## Control Flow
There is no runtime control flow. Inclusion of this file changes how later debug-format selection macros resolve during target configuration.

## Dependencies
- Depends on the surrounding GCC configuration recognizing `DWARF2_DEBUGGING_INFO`, `PREFERRED_DEBUGGING_TYPE`, and `DWARF2_DEBUG`.
- Requires correct inclusion order so the preferred debugging type can be overridden cleanly.

## Integration Points
- Meant to be mixed into a target configuration that wants DWARF2 without re-specifying the entire debug stack.
- Influences backend and assembler emission indirectly by changing the selected debug format for generated objects.

## Risks
- Minimal local risk, but broad global effect: including this fragment changes default debug behavior project-wide for any target that uses it.
- Because the file is so small, accidental inclusion can be easy to miss during debugging of debug-info regressions.

## Test/Build Signals
- The main signal is generated object debug info: builds using this fragment should default to DWARF2.
- There is little standalone compile surface, so regressions would show up as changed debug sections rather than syntax or link failures.
