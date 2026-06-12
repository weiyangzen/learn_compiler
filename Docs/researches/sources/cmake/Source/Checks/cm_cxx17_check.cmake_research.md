# Research: sources/cmake/Source/Checks/cm_cxx17_check.cmake

## Purpose
Implements the configure-time probe for the subset of C++17 constructs CMake relies on.

## Important APIs/Data Structures
- Key result variables are `CMake_CXX17_WORKS` and `CMake_CXX17_BROKEN`.
- The script compiles `cm_cxx17_check.cpp` in C++17 mode and forces failure on a known bad `gets`-related diagnostic pattern.

## Control Flow
- Like the C++14 probe, it first verifies the toolchain exposes a standard flag for C++17, then runs `try_compile`, applies compiler-specific overrides, and records the result to normal CMake logs.
- If the cached `WORKS` result is false, `CMake_CXX17_BROKEN` is set so later configuration can react consistently.

## Dependencies
- Depends on `cm_message_checks_compat.cmake` and the companion C++17 probe source.

## Integration Points
- Used by top-level compiler feature evaluation to block C++17-dependent code paths on insufficient toolchains.

## Risks
- As with other probe scripts, compiler-id gating and hard-coded diagnostic patterns may need maintenance as compilers evolve.
- The probe is scoped to required constructs, not general conformance.

## Test/Build Signals
- Signals are the cached result variables, pass/fail status messages, and output/error log entries from `try_compile`.
