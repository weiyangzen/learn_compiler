# Research: sources/gcc/gcc/config/rs6000/eabi.h

## Purpose
This header defines the core RS/6000 embedded ELF EABI target overlay, turning on EABI defaults and publishing embedded-system preprocessor markers.

## Important APIs/Data Structures
- `TARGET_DEFAULT` is set to `OPTION_MASK_EABI`.
- `NAME__MAIN` is defined as `"__eabi"` and `INVOKE__main` is enabled, directing startup code to run the EABI initializer.
- `TARGET_OS_CPP_BUILTINS()` defines `__embedded__`, standard `PPC` markers, and embedded system assertions while delegating shared SYSV builtins to `TARGET_OS_SYSV_CPP_BUILTINS()`.

## Control Flow
There is no local runtime flow. The effect is through macro substitution during option setup, startup-file generation, and preprocessor builtin emission.

## Dependencies
- RS/6000 option-mask definitions.
- Shared SYSV builtin hook `TARGET_OS_SYSV_CPP_BUILTINS()`.
- Runtime/startup code that expects the `__eabi` initializer symbol.

## Integration Points
This file is a configuration fragment for embedded ELF RS/6000 targets. It affects default code-generation mode, startup sequencing, and predefined macros seen by user code and headers.

## Risks
- Changing `NAME__MAIN` or `INVOKE__main` impacts startup sequencing and GOT initialization.
- The file assumes the target runtime follows EABI conventions; using it with mismatched libraries would fail at link or startup time.

## Test/Build Signals
Signals are default `-meabi` behavior, presence of `__embedded__` in predefined macros, and working startup/runtime initialization for embedded ELF builds.
