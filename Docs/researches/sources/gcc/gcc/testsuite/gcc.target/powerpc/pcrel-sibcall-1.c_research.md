# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/pcrel-sibcall-1.c

## Purpose
This testcase checks generated PowerPC assembly for `pcrel-sibcall-1.c`. The file centers on `x`, `y`, `sib_call`, `normal_call`.

## Important APIs/Data Structures
Defines entry points/helpers: `x`, `y`, `sib_call`, `normal_call`, `xx`, `notoc_sibcall`, `extern_sibcall`. References external declarations: `yy`.

## Control Flow
Each helper is intentionally straight-line so the backend pattern matcher sees a single canonical expression to lower.

## Dependencies
Effective-target gates: `powerpc_elfv2`, `power10_ok`. Compilation depends on options such as `-mdejagnu-cpu=power10 -O2`.

## Integration Points
The file integrates with GCC's `gcc.target/powerpc` DejaGnu suite, so its observable contract is either runtime success or a backend assembly match.

## Risks
The main risk is false failure from backend code-generation drift rather than functional algorithm complexity.

## Test/Build Signals
DejaGnu action: `compile`. Execution is gated by target capability checks, so skipped results are expected on unsupported hardware/configurations. The directives pin optimization/subtarget options to make codegen reproducible: `-mdejagnu-cpu=power10 -O2`.
