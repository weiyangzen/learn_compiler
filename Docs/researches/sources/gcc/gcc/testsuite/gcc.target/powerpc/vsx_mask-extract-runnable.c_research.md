# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/vsx_mask-extract-runnable.c

## Purpose
- Primary test mode is `run { target { power10_hw } }, link { target { ! power10_hw } }` under DejaGnu, so the file's role is to validate target-specific compiler behavior rather than provide reusable program logic.
- This runnable PowerPC test validates newer vector mask or predicate-manipulation operations using concrete element-by-element expected results, not just instruction scans.
- Local test commentary indicates intent such as: `Check that the expected 128-bit instructions are generated if the processor supports the 128-bit integer instructions.`; `vextractbm`.

## Important APIs/Data Structures
- Uses Altivec/VSX vector types and overloaded intrinsics from `altivec.h`; these types are the main data model the test feeds into the backend.
- `abort()` is the failure signaling API for runnable cases, collapsing any mismatch into a simple non-zero termination visible to DejaGnu.
- Defined functions/macros exposed to the test harness include `main`.
- Important vector data shapes mentioned directly in the file: `vector unsigned char`, `vector unsigned short`, `vector unsigned int`, `vector unsigned long`, `vector __uint128_t`.

## Control Flow
- `main` drives the scenario end-to-end, initializes representative inputs, invokes the target operation, and uses `abort()` or direct comparisons to signal failure.
- The test executes the same operation across multiple element widths or immediates and compares every lane, which makes control flow repetitive but semantically exhaustive for the chosen cases.
- At the harness level the flow is driven by directives: `dg-do run { target { power10_hw } }`; `dg-do link { target { ! power10_hw } }`; `dg-final { scan-assembler-times {\mvextractbm\M} 1 }`; `dg-final { scan-assembler-times {\mvextracthm\M} 1 }`; `dg-final { scan-assembler-times {\mvextractwm\M} 1 }`; `dg-final { scan-assembler-times {\mvextractdm\M} 1 }`; ....

## Dependencies
- Depends on the PowerPC backend, DejaGnu target selectors, and the target options embedded in `dg-options`/`dg-require-effective-target` directives.
- Direct source dependencies are `stdio.h`, `stdlib.h`, `altivec.h`.
- Compilation options are part of the dependency surface: `dg-options "-mdejagnu-cpu=power10 -O2 -save-temps"`.
- Target gating depends on directives such as `dg-require-effective-target power10_ok`; `dg-require-effective-target int128`.

## Integration Points
- Integrates directly with GCC PowerPC builtin lowering and vector type handling through `altivec.h` overload resolution.
- At runtime it relies on the DejaGnu execute harness to run the produced binary on hardware or an appropriate simulator.
- The file directly composes with sibling test fixtures via `stdio.h`, `stdlib.h`, `altivec.h`.

## Risks
- Runtime checks assume the target effective-target predicate accurately represents executable support; mismatches show up as environment failures rather than logic bugs.
- The expected values encode lane numbering and endianness-sensitive semantics, so backend interpretation mistakes show up as data mismatches.
- The optional `DEBUG` path shows the runnable test was written for interactive triage, but normal execution still collapses all failures to `abort()`, which hides partial-state detail in automation logs.

## Test/Build Signals
- Instruction-count scans make the file sensitive to exact lowering choices, not just presence/absence of a capability.
