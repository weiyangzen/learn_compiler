# Research: sources/gcc/gcc/config/vms/vms-f.cc

## Purpose
`vms-f.cc` is a minimal VMS support file used only by Fortran front ends. It provides a stub `vms_c_register_includes` implementation so the common VMS target interface can link without pulling in the C-family include-module behavior.

## Important APIs/Data Structures
- Public function: `vms_c_register_includes (const char *sysroot, const char *iprefix, int stdinc)`.
- There are no local data structures; all parameters are marked unused.

## Control Flow
- The single function is a no-op. When called from a Fortran-oriented build or initialization path, it immediately returns without modifying include paths.

## Dependencies
- Includes GCC configuration headers `config.h`, `system.h`, `coretypes.h`, and `tm.h`.
- Depends on the broader VMS target headers expecting a symbol named `vms_c_register_includes`.

## Integration Points
- Acts as an alternate implementation of the same hook used by `vms.h` through `TARGET_EXTRA_INCLUDES`.
- Prevents C-specific include-module logic from being applied to Fortran front ends.

## Risks
- The main risk is interface drift: if callers begin expecting nontrivial behavior or the signature changes, this stub can become insufficient while still compiling.
- Because it is intentionally empty, missing Fortran-specific include needs would not be addressed here.

## Test/Build Signals
- Build signal: successful linkage of VMS-enabled Fortran front ends confirms the stub satisfies the expected symbol.
- Behavioral signal: absence of added include directories is the intended result, so preprocessing/path tests for Fortran should verify no C-module injection occurs.
