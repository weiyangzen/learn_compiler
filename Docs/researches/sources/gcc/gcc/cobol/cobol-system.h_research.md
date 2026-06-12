# Research: sources/gcc/gcc/cobol/cobol-system.h

## Purpose
`cobol-system.h` is the shared include/bootstrap header for the GCC COBOL frontend. It prepares the GCC internal include environment, enables specific standard-library containers before `system.h` poisoning rules apply, and defines a COBOL-specific diagnostic attribute macro.

## Important APIs/Data Structures
- It includes GCC's `config.h` first, then enables `__STDC_FORMAT_MACROS`.
- It sets `INCLUDE_STRING`, `INCLUDE_VECTOR`, `INCLUDE_MAP`, `INCLUDE_SET`, `INCLUDE_LIST`, and `INCLUDE_ALGORITHM` before including GCC `system.h`.
- `ATTRIBUTE_GCOBOL_DIAG(m, n)` expands to GCC's typed diagnostic format attribute when checking builds permit it.

## Control Flow
There is no executable control flow. The effect is entirely at preprocessing and compilation time through include ordering and macro configuration.

## Dependencies
The file depends on GCC's internal `config.h` and `system.h` contracts. It also assumes the frontend needs standard containers such as `map`, `set`, `list`, `deque`, and unordered containers in files that include it.

## Integration Points
Almost every COBOL frontend source in this subset includes this header first. That makes it the common bridge between GCC core headers and the frontend's C++ code.

## Risks
This header is sensitive to include order. Moving `system.h`, changing the `INCLUDE_*` set, or altering `ATTRIBUTE_GCOBOL_DIAG` can break large parts of the frontend in non-obvious ways, especially where GCC's header poisoning rules are involved.

## Test/Build Signals
Build success is the main signal here. If this header regresses, failures will appear as missing container declarations, poisoned standard-library usage, or lost compile-time format checking across many COBOL frontend translation units.
