# Research: sources/gcc/gcc/config/aarch64/aarch64-passes.def

## Purpose
This file declares where AArch64-specific optimization and codegen passes are inserted into GCC’s pass pipeline.

## Important APIs/data structures
- It uses `INSERT_PASS_BEFORE` and `INSERT_PASS_AFTER` macros to splice target passes into generic pass lists.
- The visible pass placements cover `pass_aarch64_early_ra`, `pass_fma_steering`, `pass_track_speculation`, `pass_switch_pstate_sm`, `pass_late_track_speculation`, `pass_insert_bti`, `pass_ldp_fusion`, and `pass_narrow_gp_writes`.

## Control flow
- There is no runtime control flow in the file itself.
- GCC’s pass-builder includes this file with macro definitions that convert each line into pipeline wiring.
- The ordering reveals intended phase relationships, such as speculation tracking before block reordering or late thread prologue/epilogue, and narrow-GP-writes before CFG teardown.

## Dependencies
- Depends on all referenced pass factories/classes existing in the AArch64 backend.
- Consumed by GCC’s pass-registration machinery, not compiled standalone.

## Integration points
- Directly ties `aarch64-ldp-fusion.cc`, `aarch64-narrow-gp-writes.cc`, and `aarch64-speculation.cc` into the optimization pipeline.
- Encodes architectural sequencing constraints, for example the two insertion points for `pass_ldp_fusion` and the split normal/late speculation passes.

## Risks
- Incorrect placement can silently change legality or profitability by running a pass before required analyses exist or after relevant structure has been destroyed.
- Because this file is concise, pass-order regressions are easy to introduce during maintenance if broader pipeline assumptions are not revisited.

## Test/build signals
- Successful pass registration is a build-time signal; behavioral correctness is validated through broad codegen regressions.
- The file is especially important for phase-ordering tests and for debugging why a target pass did or did not run.
