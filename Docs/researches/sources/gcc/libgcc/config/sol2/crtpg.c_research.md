# Research: sources/gcc/libgcc/config/sol2/crtpg.c

## Purpose
Hooks Solaris CRT startup into libgcc profiling support by calling `monstartup` early and registering `_mcleanup` through `atexit`.

## Important APIs/Data Structures
- Functions: __start_crt_compiler.
- External helper dependencies declared here: monstartup, _mcleanup.
- Included headers: <stdlib.h>.

## Control Flow
Entry logic is centered on `__start_crt_compiler`.

## Dependencies
- Direct headers: <stdlib.h>.
- External symbols/helpers: monstartup, _mcleanup.

## Integration Points
- Exposes libgcc/runtime entrypoints such as __start_crt_compiler for compiler-emitted calls or runtime startup hooks.
- Integrates with Solaris CRT startup and profiling instrumentation conventions rather than the generic ELF startup path.

## Risks
- The main risk is ABI drift between this target-specific file and the compiler/runtime code that assumes its exact semantics.

## Test/Build Signals
- Build signal: this file is compiled only for its target/configuration slice, so successful assembly/compilation is an immediate target-support indicator.
- Test signal: startup/shutdown regressions show up as process initialization failures, constructor/destructor ordering bugs, or profiling hook misbehavior.
- Test signal: validated by profiling-enabled links and by successful creation of `gmon.out`/`PROFDIR` output in instrumented programs.
