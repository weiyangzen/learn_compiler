# Research: sources/gcc/gcc/config/aarch64/aarch64-speculation.cc

## Purpose
This file implements late RTL speculation-tracking and mitigation for AArch64, targeting conditional-control-flow speculation issues such as Spectre v1 style behavior. It instruments control flow, calls, returns, and non-local gotos to maintain a tracker that distinguishes architecturally correct execution from mis-speculated paths.

## Important APIs/data structures
- `aarch64_speculation_clobber_sp()` emits the pre-call/return sequence that encodes tracker state into `SP`.
- `aarch64_speculation_establish_tracker()` rebuilds the tracker from `SP`.
- `aarch64_do_track_speculation()` is the main pass body.
- `pass_track_speculation` wraps the logic as an `rtl_opt_pass`, parameterized by `is_late`.
- Factories `make_pass_track_speculation` and `make_pass_late_track_speculation` expose the normal and late variants.

## Control flow
- The main pass first scans basic blocks for conditional branches, returns, and non-local goto exits.
- For conditional branches, it creates tracker-update sequences for branch and fallthrough edges using `gen_speculation_tracker` / `gen_speculation_tracker_rev` and inserts them on CFG edges.
- It then rescans blocks for non-local-goto targets and call sequences, inserting tracker establishment after labels when needed and encoding/decoding tracker state around calls while optimizing away redundant transfers within a block.
- If returns or tailcalls were seen before the pass knew tracking was necessary, it performs a second fixup pass to insert the missing SP-clobber sequence.
- When any tracking is needed, it inserts initial tracker establishment on the function entry edge and commits all edge insertions.
- The pass gate selects the normal or late pass depending on `TARGET_STREAMING_COMPATIBLE`, matching the comment that `switch_pstate_sm` can introduce conditional branches later for streaming-compatible code.

## Dependencies
- Uses GCC RTL, CFG, DF, and pass infrastructure: `cfgrtl.h`, `cfgbuild.h`, `basic-block.h`, `emit-rtl.h`, `tree-pass.h`, `recog.h`.
- Relies on AArch64-specific pattern generators and register constants such as `SPECULATION_TRACKER_REGNUM` and `SPECULATION_SCRATCH_REGNUM`.
- Consults instruction attributes like `get_attr_speculation_barrier` and `get_attr_is_call`.

## Integration points
- Registered in `aarch64-passes.def` both before block reordering and before late prologue/epilogue insertion.
- Coordinates with streaming-compatible code generation by splitting into normal and late variants.
- The tracker protocol uses `SP` as an ABI-compatible carrier across calls, so it integrates with both instrumented and non-instrumented callees.

## Risks
- This pass edits low-level control-flow and call/return sequences late in the pipeline; phase-order mistakes could break CFG invariants or prologue/epilogue assumptions.
- The mitigation relies on architectural properties of `CSEL`, `SP`, and `CSDB`-related barriers described in comments; hardware-model or backend changes need careful review.
- Tailcall, noreturn-call, and exception-edge cases are handled specially and are easy places for latent bugs.

## Test/build signals
- The file contains extensive explanatory comments, which is typical for security-mitigation code with non-obvious invariants.
- Standard pass-data/factory integration and explicit dual-pass registration are clear build signals.
- Validation is likely through targeted codegen/security regression tests and RTL dump inspection rather than unit tests.
