# Research: sources/gcc/gcc/config/sh/rtems.h

## Purpose
This header supplies SH RTEMS COFF targets with the expected preprocessor identity. Its entire role is to define the RTEMS builtins visible to user code and conditional compilation.

## Important APIs/Data Structures
- `TARGET_OS_CPP_BUILTINS()` defines `__rtems__` and asserts `system=rtems`.
- No additional functions, structs, or linker specs are present in this file.

## Control Flow
- The builtin macro runs during preprocessor-target initialization.
- Every compile for the selected target receives the RTEMS identity macros automatically.

## Dependencies
- Depends on the GCC builtin-definition helpers `builtin_define` and `builtin_assert`.
- Assumes the surrounding SH RTEMS COFF configuration provides the rest of the ABI, object-format, and link behavior.

## Integration Points
- Used by SH RTEMS COFF configurations to keep user-visible OS macros consistent with the runtime environment.
- Often paired with other RTEMS-target files that control startup, libraries, and object format.

## Risks
- The file is simple, but divergence from the ELF RTEMS variant would create confusing OS-macro inconsistencies across formats.
- Because it only defines macros, missing inclusion is easy to overlook until a user header checks `__rtems__`.

## Test/Build Signals
- Preprocessor tests should confirm `__rtems__` and `system=rtems` for SH RTEMS COFF targets.
- There are no direct runtime hooks here; failures would usually appear as missing conditional-compilation paths in user code.
