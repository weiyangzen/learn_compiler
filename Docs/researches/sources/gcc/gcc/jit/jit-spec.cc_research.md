# Research: sources/gcc/gcc/jit/jit-spec.cc

## Purpose
This file provides the minimal language-hook stubs needed for the JIT “front end” to satisfy GCC driver expectations. It explicitly declines to participate in driver option filtering or pre-link work.

## Important APIs/data structures
- `lang_specific_driver(...)`: no-op filter hook for decoded command-line options.
- `lang_specific_pre_link()`: returns success without doing work.
- `lang_specific_extra_outfiles`: exported integer set to `0`.

## Control flow
There is effectively no control flow. GCC can call the hooks during driver orchestration, but each hook immediately returns because JIT compilation does not use the ordinary front-end/driver pipeline in the same way as a language front end.

## Dependencies
- Core GCC build headers: `config.h`, `system.h`, `coretypes.h`.
- GCC option and driver structures are referenced via function signatures but not manipulated.

## Integration points
- Satisfies GCC’s expected lang-spec hook symbols so the JIT frontend links cleanly into the compiler.
- Acts as a compatibility shim rather than a feature-bearing module.

## Risks
- The dummy implementation is correct only as long as JIT mode truly needs no driver-specific preprocessing or link staging.
- If GCC’s hook contract changes, this file could silently become incomplete because it intentionally ignores its inputs.

## Test/build signals
- The comments repeatedly say “Not used for jit,” which is a strong build-time signal that this exists to satisfy interfaces rather than behavior.
- Successful linkage of the JIT frontend against GCC’s driver hook expectations is the main validation signal.
