# Research: sources/gcc/gcc/gimple-predict.h

## Purpose
This header defines the inline accessor and constructor API for `GIMPLE_PREDICT` statements. These statements annotate GIMPLE with branch-prediction metadata, and the file exists to encode and decode that metadata consistently from the statement’s `subcode`.

## Important APIs/Data Structures
The key inline APIs are:
- `gimple_predict_predictor` / `gimple_predict_set_predictor`,
- `gimple_predict_outcome` / `gimple_predict_set_outcome`,
- `gimple_build_predict`,
- `is_gimple_predict`.

The data layout is simple but important: predictor kind and taken/not-taken outcome are bit-packed into `gs->subcode`, with `GF_PREDICT_TAKEN` used as the outcome bitmask.

## Control Flow
There is no multi-step algorithm here. The control flow is straightforward:
- validate the statement kind with `GIMPLE_CHECK`,
- read or mutate `subcode`,
- build new prediction nodes with `gimple_alloc`,
- classify nodes by `gimple_code (gs) == GIMPLE_PREDICT`.

## Dependencies
The header depends directly on `predict.h` for the `br_predictor` and `prediction` enums and on GIMPLE core allocation/checking infrastructure. It assumes that all predictor enumerators fit below the `GF_PREDICT_TAKEN` bit.

## Integration Points
This API is used anywhere GCC creates, inspects, or prints prediction annotations. The pretty-printer in `gimple-pretty-print.cc` is one immediate consumer, turning these nodes into comments like “predicted likely/unlikely by ... predictor.”

## Risks
- The encoding is compact but fragile: if predictor enum space outgrows the reserved low bits, the representation breaks.
- Because everything is inline and mutates raw `subcode`, misuse bypasses stronger type safety.
- This file only handles storage, not semantic validation of whether a prediction is appropriate at a given CFG point.

## Test/Build Signals
The main local safeguard is `gcc_assert ((int) END_PREDICTORS <= GF_PREDICT_TAKEN)` in `gimple_build_predict`. Useful validation includes round-tripping predictor/outcome values, building new prediction nodes, and ensuring non-`GIMPLE_PREDICT` inputs trip the internal checks in checking builds.
