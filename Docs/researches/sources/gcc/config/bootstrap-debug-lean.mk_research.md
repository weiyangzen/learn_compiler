# Research: sources/gcc/config/bootstrap-debug-lean.mk

## Purpose
`bootstrap-debug-lean.mk` enables a stricter compare-debug mode that compares internal compiler state during stage3 rather than just stripped object files.

## Important APIs/data structures
It sets `STAGE2_CFLAGS += -fcompare-debug=`, `STAGE3_CFLAGS += -fcompare-debug`, and `do-compare` to `contrib/compare-debug`.

## Control flow
Stage2 builds with an empty `-fcompare-debug=` form, stage3 builds with `-fcompare-debug`, and the compare step uses `compare-debug` to validate that debug-info toggling does not affect internal state or output.

## Dependencies
It depends on GCC's `-fcompare-debug` machinery and the `compare-debug` helper.

## Integration points
This fragment is one of GCC's selectable bootstrap debug configurations and can be combined with other compare-debug helpers.

## Risks
The comments note it is slower because of additional dumping and recompilation during stage3. Nondeterministic internal state can also cause noisy failures.

## Test/build signals
Signals are `-fcompare-debug` flags in stage2/stage3 commands and explicit `compare-debug` runs during bootstrap comparison.
