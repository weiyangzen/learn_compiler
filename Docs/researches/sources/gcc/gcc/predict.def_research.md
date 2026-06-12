# Research: sources/gcc/gcc/predict.def

## Purpose
`predict.def` is the declarative source of truth for GCC branch predictors. It enumerates predictor ids, human-readable names, default hitrates, and flags, allowing multiple translation units to generate synchronized enums, metadata tables, and tests from one ordered list.

## Important APIs/Data Structures
- The file is consumed through the `DEF_PREDICTOR(ENUM, NAME, HITRATE, FLAGS)` macro protocol.
- Each entry provides:
  - `ENUM`: the `br_predictor` enumerator name.
  - `NAME`: debug/dump label.
  - `HITRATE`: predictor probability, often via constants like `PROB_VERY_LIKELY` or `HITRATE(90)`.
  - `FLAGS`: currently used for behavior such as `PRED_FLAG_FIRST_MATCH`.
- The ordering of entries is substantive; comments state that first-match combination honors the order in this file.

## Control Flow
- There is no runtime control flow in the file itself; its effect comes from repeated inclusion.
- In `predict.h`, inclusion under a different macro expands the `br_predictor` enum.
- In `predict.cc`, inclusion expands `predictor_info[]` and also the selftest predictor table.
- Because “first match” predictors use file order as precedence, edits here change downstream combination behavior without changing algorithm code.

## Dependencies
- Depends on the includer defining `DEF_PREDICTOR` appropriately before inclusion.
- Uses symbolic probability constants and flags that must exist in the includer’s context, such as `PROB_ALWAYS`, `PROB_UNINITIALIZED`, `HITRATE(...)`, and `PRED_FLAG_FIRST_MATCH`.
- Closely coupled to `predict.h` and `predict.cc`, which both include it.

## Integration Points
- Drives `enum br_predictor` generation in `predict.h`.
- Drives `predictor_info[]` in `predict.cc`, which is then used by prediction emission, probability lookup, dumping, and selftests.
- Encodes language- or feature-specific heuristics, including generic control-flow cases, builtins, loop predictors, call predictors, and Fortran-specific predictors.
- Acts as the stable vocabulary shared by GIMPLE hints, RTL notes, and diagnostic dumps.

## Risks
- Reordering entries can silently change first-match precedence and therefore branch-probability outcomes.
- Incorrect hitrates or flags affect all consumers at once because the file is multiplied into enum definitions, tables, and tests.
- The file mixes exact predictors (`PROB_UNINITIALIZED` later resolved by analysis) and heuristic predictors; misuse of those classes can break combination logic in subtle ways.

## Test/Build Signals
- `predict.cc`’s `CHECKING_P` selftest explicitly re-includes this file and verifies non-uninitialized predictor values stay within the expected 50–100% range.
- The file is pure macro data, so build failures usually show up as enum/table expansion errors in includers rather than here directly.
- Extensive inline comments document intended semantics and precedence, which act as the main maintenance signal for safe edits.
