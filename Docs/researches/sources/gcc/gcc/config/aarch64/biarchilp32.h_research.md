# Research: sources/gcc/gcc/config/aarch64/biarchilp32.h

## Purpose
Selects ILP32 as the default AArch64 ABI/data model for bi-arch configurations during target configuration.

## Important APIs/Data Structures
Defines only two macros: `AARCH64_ABI_DEFAULT` as `AARCH64_ABI_ILP32` and `TARGET_DATA_MODEL` as `2`.

## Control Flow
There is no runtime flow. The file is meant to be included very early so later OS-specific headers can override or extend defaults.

## Dependencies
Depends on surrounding target configuration code understanding the `AARCH64_ABI_*` and `TARGET_DATA_MODEL` macros.

## Integration Points
Used by GCC target-configuration headers when constructing a compiler that supports both ABIs but should default to ILP32. Downstream specs and ABI-sensitive type definitions consume these macro values.

## Risks
Because it is just two macros, the main risk is inclusion order. If it is not included first, later headers may see the wrong default ABI and silently produce a mismatched toolchain configuration.

## Test/Build Signals
Signals come from configure/build-time target selection and from compiler behavior such as default `sizeof(long)` or emitted ABI tags. The header itself has no executable content.
