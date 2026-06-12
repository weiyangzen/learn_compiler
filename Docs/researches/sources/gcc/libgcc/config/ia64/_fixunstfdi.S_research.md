# Research: sources/gcc/libgcc/config/ia64/_fixunstfdi.S

## Purpose
Wraps the IA-64 implementation that converts quad precision to unsigned 64-bit integer form while preserving legacy exported symbol names.

## Important APIs/Data Structures
The file defines selector macro `L_fixunstfdi` so `config/ia64/lib1funcs.S` emits the relevant helper body. In shared builds it also renames `__fixunstfti` to a `_compat` symbol and re-exports the old ABI name with `.symver`.

## Control Flow
The file itself has no algorithmic steps beyond preprocessor selection and post-include symbol aliasing. Actual conversion instructions come from the shared IA-64 assembly implementation file.

## Dependencies
Depends on `config/ia64/lib1funcs.S` for executable code and on ELF symbol versioning for compatibility exports in shared builds.

## Integration Points
It is part of libgcc’s strategy of centralizing IA-64 helper bodies while presenting multiple public symbol names required by historical GCC ABIs.

## Risks
Any mismatch between selector macro names and the include file’s conditional blocks would silently drop or rename a runtime helper. Symbol-version mistakes would show up as link or ABI regressions.

## Test/Build Signals
Build signals are successful assembly plus correct symbol tables in shared libgcc. Runtime signals come from compiler-generated conversion helper calls resolving to the expected public names.
