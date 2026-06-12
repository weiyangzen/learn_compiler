# Research: sources/gcc/gcc/config/aarch64/aarch64-sched-dispatch.h

## Purpose
This header declares the AArch64 dispatch-scheduling hooks and the `dispatch_window` helper class that backs them.

## Important APIs/data structures
- Hook declarations: `aarch64_sched_dispatch_do(rtx_insn *, int)` and `aarch64_sched_dispatch(rtx_insn *, int)`.
- `class dispatch_window` exposes construction from `dispatch_constraint_info`, window-fit queries, constraint lookup, instruction insertion, violation testing, and debug printing.
- Internal state consists of max-slot pointers, mutable free-slot storage, a callback returning `vec<std::pair<int, int>>`, and a violation bit.

## Control flow
- The header contains declarations only; logic lives in the corresponding `.cc` file.
- The class API makes clear that scheduling is modeled as repeated fit-check and add-to-window operations.

## Dependencies
- Relies on forward visibility of GCC types such as `rtx_insn`, `vec`, `FILE`, and `dispatch_constraint_info` from the including context.
- Guarded by `GCC_AARCH64_SCHED_DISPATCH_H`.

## Integration points
- Included by AArch64 scheduling code and likely by target-hook registration code that needs the public hook prototypes.
- Its callback type ties the class directly to tune-model-provided dispatch classification logic.

## Risks
- Because the callback and type prerequisites are not self-contained in this header, include ordering and context matter.
- The use of raw pointers for slot arrays means construction/destruction discipline in the implementation is important.

## Test/build signals
- The header is thin; practical validation comes from the implementation and scheduler integration tests.
- Its public class shape is a signal that dispatch-window logic is intended to be reusable within the AArch64 scheduling subsystem, not merely file-local.
