# Research: sources/gcc/libgcc/config/sol2/crtp.c

## Purpose
Provides a weak no-op `_mcount` so non-profiling Solaris binaries can still link if some objects were compiled with profiling instrumentation.

## Important APIs/Data Structures
- Functions: __attribute__.

## Control Flow
Entry logic is centered on `__attribute__`.

## Dependencies
- This file has no direct C-level dependencies beyond toolchain/assembler support.

## Integration Points
- Exposes libgcc/runtime entrypoints such as __attribute__ for compiler-emitted calls or runtime startup hooks.
- Integrates with Solaris CRT startup and profiling instrumentation conventions rather than the generic ELF startup path.

## Risks
- The main risk is ABI drift between this target-specific file and the compiler/runtime code that assumes its exact semantics.

## Test/Build Signals
- Build signal: this file is compiled only for its target/configuration slice, so successful assembly/compilation is an immediate target-support indicator.
- Test signal: startup/shutdown regressions show up as process initialization failures, constructor/destructor ordering bugs, or profiling hook misbehavior.
- Test signal: validated by profiling-enabled links and by successful creation of `gmon.out`/`PROFDIR` output in instrumented programs.
