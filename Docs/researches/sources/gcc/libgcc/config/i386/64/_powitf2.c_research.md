# Research: sources/gcc/libgcc/config/i386/64/_powitf2.c

## Purpose
Provides an x86-64 wrapper that instantiates a generic libgcc helper from `libgcc2.c` and, in shared builds, attaches compatibility and current ELF symbol versions around it.

## Important APIs/Data Structures
- A `L_*` selector macro chooses the matching helper body inside `libgcc2.c`.
- In `SHARED` builds the public symbol is renamed to a `_shared` variant before inclusion.
- Alias declarations and `.symver` directives publish compatibility and default exported names on ELF targets.

## Control Flow
The file performs no arithmetic directly. Preprocessing optionally renames the symbol, includes `libgcc2.c` to emit the real helper, and then attaches versioned aliases for shared-library ABI continuity.

## Dependencies
Depends on `libgcc2.c`, ELF symbol-version support, and the target ABI for the selected helper signature.

## Integration Points
This wrapper integrates generic libgcc arithmetic with the x86-64 shared-library ABI so old and new binaries can resolve compatible symbol versions.

## Risks
The main risk is ABI drift rather than algorithmic logic: alias or version-tag changes would break binary compatibility even if the included implementation stays correct.

## Test/Build Signals
Build signal is the expected symbol-version table in shared libgcc and ordinary symbol presence in static builds. Runtime signal is compatibility testing with binaries linked against older GCC releases.
