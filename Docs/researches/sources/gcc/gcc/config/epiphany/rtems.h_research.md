# Research: sources/gcc/gcc/config/epiphany/rtems.h

## Purpose
Adds the RTEMS operating-system overlay for Epiphany targets by defining OS preprocessor builtins and enabling `.init/.fini` usage semantics expected by RTEMS.

## Important APIs/Data Structures
- `HAS_INIT_SECTION` advertises init/fini section support.
- `TARGET_OS_CPP_BUILTINS()` defines `__rtems__`, `__USE_INIT_FINI__`, and the `system=rtems` assertion.

## Control Flow
This header is declarative. GCC uses the macros during preprocessing and runtime support selection:
1. Builtin setup marks the compilation as RTEMS-targeted.
2. Runtime/startup code can key off init/fini availability.

## Dependencies
- Designed to sit on top of the Epiphany target configuration.
- Assumes RTEMS headers/runtime expect `__USE_INIT_FINI__`.

## Integration Points
- Typically included in an Epiphany target configuration chain for RTEMS triples.
- Cooperates with generic startup-section behavior from ELF/CRT support.

## Risks
- Small file, but these macros are ABI/environment-visible; wrong predefines would misroute conditional compilation.
- `HAS_INIT_SECTION` must remain consistent with the actual startup/runtime objects provided by the RTEMS port.

## Test/Build Signals
- Relevant checks are preprocessor macro tests and successful RTEMS target builds/links that use constructor/destructor sections.
