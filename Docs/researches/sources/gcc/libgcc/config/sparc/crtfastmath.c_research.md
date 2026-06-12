# Research: sources/gcc/libgcc/config/sparc/crtfastmath.c

## Purpose
Installs a constructor that enables SPARC non-standard fast-math behavior by setting the FSR `NS` bit at process startup.

## Important APIs/Data Structures
- Functions: __attribute__.
- Key macros/constants: FPRS_NS.

## Control Flow
Entry logic is centered on `__attribute__`.

## Dependencies
- Depends on the SPARC `%fsr` register semantics and constructor execution at load time.

## Integration Points
- Exposes libgcc/runtime entrypoints such as __attribute__ for compiler-emitted calls or runtime startup hooks.

## Risks
- The main risk is ABI drift between this target-specific file and the compiler/runtime code that assumes its exact semantics.

## Test/Build Signals
- Build signal: this file is compiled only for its target/configuration slice, so successful assembly/compilation is an immediate target-support indicator.
- Test signal: startup/shutdown regressions show up as process initialization failures, constructor/destructor ordering bugs, or profiling hook misbehavior.
