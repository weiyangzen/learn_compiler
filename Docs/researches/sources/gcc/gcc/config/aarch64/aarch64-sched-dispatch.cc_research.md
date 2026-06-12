# Research: sources/gcc/gcc/config/aarch64/aarch64-sched-dispatch.cc

## Purpose
This file implements AArch64 dispatch-scheduling target hooks. It tracks a per-window resource model provided by the tuning data and tells the scheduler whether an instruction fits the current dispatch window or whether adding it would violate dispatch constraints.

## Important APIs/data structures
- `class dispatch_window` stores maximum slots, remaining slots, a constraint callback, and a violation flag.
- Key methods are `fits_window`, `get_constraints`, `add_insn_to_window`, `has_violation`, `print_window`, and the private `reset_constraints`.
- Global helper state is held in `current_dispatch_window`.
- Public hooks are `aarch64_sched_dispatch_do(rtx_insn *, int)` and `aarch64_sched_dispatch(rtx_insn *, int)`.
- `dispatch_constraint_info` and `aarch64_tune_params.dispatch_constraints` provide the tuning-model side of the interface.

## Control flow
- `init_dispatch_window` builds a `dispatch_window` from the current tune model.
- `aarch64_sched_dispatch_do` responds to scheduler driver modes: it initializes the window on `DISPATCH_INIT` and adds instructions on `ADD_TO_DISPATCH_WINDOW`.
- `add_insn_to_window` queries the instruction’s constraints, resets the window if the instruction no longer fits, then decrements free slots and marks violations when counts go negative.
- `aarch64_sched_dispatch` enables the mechanism only when the tune model sets `AARCH64_EXTRA_TUNE_DISPATCH_SCHED`, reload has completed, and scheduler fusion is off. It then answers scheduler queries like `IS_DISPATCH_ON`, `DISPATCH_VIOLATION`, and `FITS_DISPATCH_WINDOW`.

## Dependencies
- GCC scheduler and RTL infrastructure: `sched-int.h`, `insn-attr.h`, `insn-attr-common.h`, `rtl.h`.
- AArch64 target declarations from `aarch64-protos.h` and the paired header.
- Uses dump infrastructure for diagnostics and traceability.

## Integration points
- The file depends directly on `tune_params.dispatch_constraints` from `aarch64-protos.h`.
- The JSON parser has an explicit compatibility guard for the dispatch-scheduling tuning flag because this code asserts the presence of constraints.
- Scheduler hooks connect this file to GCC’s generic instruction scheduler rather than to a standalone pass.

## Risks
- The code assumes `dispatch_constraints` is present when the tune flag enables dispatch scheduling; missing data would otherwise trip assertions or null dereferences.
- Constraint callbacks are opaque and target-defined, so a bad callback can misclassify insns or produce invalid constraint indices.
- Window reset-on-overflow changes scheduling behavior significantly; incorrect slot accounting can silently bias the final schedule.

## Test/build signals
- Extensive dump support suggests validation through scheduler dumps on specific cores.
- The hook-based shape means coverage comes from scheduling tests and benchmark/codegen inspection rather than unit tests.
- Dependency on a tune-model callback and slot tables is a strong signal that core-specific regression coverage matters.
