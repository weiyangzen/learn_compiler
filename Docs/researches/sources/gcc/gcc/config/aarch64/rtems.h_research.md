# Research: sources/gcc/gcc/config/aarch64/rtems.h

## Purpose
Defines AArch64 target customizations for RTEMS, primarily by declaring initialization-section support and RTEMS-specific preprocessor builtins.

## Important APIs/Data Structures
Key items are `HAS_INIT_SECTION` and the overridden `TARGET_OS_CPP_BUILTINS()` macro that defines `__rtems__`, `__USE_INIT_FINI__`, and `system=rtems`.

## Control Flow
There is no runtime logic. The macro body runs during compiler setup to inject target predefines into the preprocessor environment.

## Dependencies
Depends on GCC target macro conventions for OS builtins and on RTEMS expecting the listed predefined macros.

## Integration Points
This header participates in AArch64 RTEMS target configuration. Front ends, runtime headers, and application code all observe the predefines it installs.

## Risks
As a small configuration header, the main risk is semantic mismatch with RTEMS conventions or missing overrides when generic AArch64 defaults are unsuitable.

## Test/Build Signals
Validation is mainly through target predefine tests and RTEMS-target bootstrap/build behavior. The presence of `__USE_INIT_FINI__` is also a useful compatibility signal for startup code.
