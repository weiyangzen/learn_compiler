# Research: sources/gcc/libgcc/config/i386/avx_resms64fx.S

## Purpose
Selects the AVX-flavored wrapper for an MS/System V x86-64 ABI bridge stub family by defining the AVX selector macro and including the shared save/restore header.

## Important APIs/Data Structures
- `MS2SYSV_STUB_AVX` switches the included header to AVX save/restore spellings or byte encodings.
- The included shared header emits the actual hidden stub symbols.

## Control Flow
There is no runtime logic in this wrapper itself: preprocessing defines the AVX mode and immediately includes the shared stub body header.

## Dependencies
Depends on the corresponding shared `resms64*.h` or `savms64*.h` header plus `i386-asm.h` macro support.

## Integration Points
These wrappers let the build system materialize separate AVX-capable objects while reusing one shared stub-body definition.

## Risks
Configuration drift is the main risk: including the wrong shared header or selector macro emits the wrong stub family under the right filename.

## Test/Build Signals
Build signal is export of the expected hidden `__avx_*` symbols and AVX save/restore instructions in the resulting object.
