# Research: sources/gcc/gcc/config/i386/rtemself.h

## Purpose
This header supplies RTEMS-specific predefined macros for ix86 ELF targets. It is a small OS overlay that identifies the target as RTEMS and requests init/fini style runtime handling.

## Important APIs/Data Structures
The key interface is `TARGET_OS_CPP_BUILTINS`, which defines `__rtems__`, defines `__USE_INIT_FINI__`, and asserts `system=rtems`. The file does not declare any data structures or driver specs.

## Control Flow
There is no runtime logic. During preprocessing setup, GCC expands `TARGET_OS_CPP_BUILTINS` and injects the RTEMS identity macros and assertion into the compilation environment.

## Dependencies
It depends on the generic target machinery that calls `TARGET_OS_CPP_BUILTINS` during preprocessor initialization. Its meaning is tied to the broader RTEMS ix86 target stack that chooses ELF and startup behavior elsewhere.

## Integration Points
This file is a narrow integration layer between the generic i386 backend and RTEMS-facing preprocessor behavior. It provides the OS identity that headers and application code may use to select RTEMS-specific paths.

## Risks
The interface is small, but the predefined macros are compatibility contracts. Changing or removing them would break conditional compilation in RTEMS-targeted code and could alter runtime initialization expectations around init/fini.

## Test/Build Signals
The main signals are preprocessing tests that confirm `__rtems__`, `__USE_INIT_FINI__`, and `system=rtems` are present for the target. Build coverage is otherwise indirect through RTEMS-targeted compilations.
