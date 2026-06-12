# Research: sources/gcc/gcc/config/s390/s390-passes.def

## Purpose

This file injects an S/390-specific RTL pass into GCC's pass pipeline. Its entire job is to request that `pass_s390_early_mach` run before the generic `pass_thread_prologue_and_epilogue` stage.

## Important APIs/Data Structures

The file consists of a single pass-registration macro invocation:

- `INSERT_PASS_BEFORE (pass_thread_prologue_and_epilogue, 1, pass_s390_early_mach);`

The important data encoded here is:

- the anchor pass name: `pass_thread_prologue_and_epilogue`
- the insertion count/position argument: `1`
- the inserted target pass: `pass_s390_early_mach`

There are no local structs, functions, or enums.

## Control Flow

There is no local runtime control flow. The file participates in pass-manager construction:

1. GCC's pass-definition machinery includes this `.def` file.
2. The `INSERT_PASS_BEFORE` macro expands into pass-pipeline registration code.
3. The resulting pipeline ensures the S/390 early machine pass runs before prologue/epilogue threading.

The meaningful sequencing decision is encoded entirely in the macro arguments.

## Dependencies

- It depends on the pass-definition infrastructure that interprets `INSERT_PASS_BEFORE`.
- It depends on both pass identifiers being valid and visible at inclusion time.
- It implicitly depends on `make_pass_s390_early_mach` or equivalent pass construction existing elsewhere in the target code.

## Integration Points

- This file is the integration point between S/390 target-specific optimization logic and GCC's global RTL pass scheduler.
- The chosen anchor pass indicates that `pass_s390_early_mach` is expected to prepare or canonicalize machine-level state before prologue/epilogue threading happens.

## Risks

- The file is tiny but brittle. If the anchor pass is renamed, removed, or reordered globally, this insertion point breaks.
- Because there is only one registration statement, there is no local fallback or conditional logic.
- Pipeline bugs caused by this file are likely to appear as later prologue/epilogue or machine-description regressions rather than as obvious syntax problems.

## Test/Build Signals

- Pass-manager build failures are the first signal if the macro signature or pass names change.
- Dumps or tests that validate RTL pass ordering are the most direct behavioral signal.
- Regressions in early S/390 machine canonicalization or prologue/epilogue handling could indicate the pass no longer runs at the intended point in the pipeline.
