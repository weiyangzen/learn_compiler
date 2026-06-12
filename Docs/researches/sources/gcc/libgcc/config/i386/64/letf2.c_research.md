# Research: sources/gcc/libgcc/config/i386/64/letf2.c

## Purpose
Provides an x86-64 shared-library wrapper around a generic soft-fp TFmode comparison helper, adding compatibility and current symbol-version aliases where required.

## Important APIs/Data Structures
- The real comparison logic comes from an included generic `soft-fp/*.c` implementation.
- Shared builds rename the active symbol, create a compatibility alias, and publish `.symver` directives.

## Control Flow
Preprocessing optionally renames the symbol, includes the generic soft-fp helper body, and then attaches the compatibility and current export names.

## Dependencies
Depends on the included generic soft-fp comparison implementation, `strong_alias`, and ELF symbol-version support.

## Integration Points
This wrapper integrates generic TFmode compare logic into the x86-64 libgcc shared-library ABI.

## Risks
The algorithmic behavior lives elsewhere; the key risk here is ABI drift in alias names or symbol versions.

## Test/Build Signals
Build signal is the expected versioned symbol table in shared libgcc. Runtime signal is compare-helper correctness and old-binary compatibility.
