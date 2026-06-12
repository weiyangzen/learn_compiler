# Research: sources/gcc/gcc/config/aarch64/tuning_models/neoversev2.h

## Purpose
Defines the Neoverse V2 tuning model and, unlike many simpler profiles, adds an explicit dispatch-constraint scheduler model for instruction issue.

## Important APIs/Data Structures
Key exports are `neoversev2_regmove_cost`, vector cost/issue tables, enum `neoversev2_dispatch_constraint_type`, `neoversev2_dispatch_max_slots`, `neoversev2_dispatch_constraint_callback`, `neoversev2_dispatch_constraint_info`, and `neoversev2_tunings`.

## Control Flow
Most of the file is declarative cost data, but `neoversev2_dispatch_constraint_callback` performs real per-insn classification based on `get_attr_neoversev2_dispatch`, accumulating `(constraint, slots)` pairs and a total-slot budget used by the dispatch scheduler. The final tune enables `AARCH64_EXTRA_TUNE_DISPATCH_SCHED` and wires the callback table into `dispatch_constraints`.

## Dependencies
Depends on `generic.h`, `vec.h`, `../aarch64-sched-dispatch.h`, machine attributes generated from the `.md` files, and external `cortexa76_extra_costs`.

## Integration Points
This header integrates with the scheduler more deeply than plain tune-only files: vectorizer costs use its issue tables, and the instruction scheduler consults its dispatch-constraint callback via `dispatch_constraint_info`.

## Risks
The callback must stay synchronized with attribute enums and hardware slot semantics. If attribute names or slot assumptions drift, scheduling quality can degrade or the dispatcher can over/under-constrain issue width.

## Test/Build Signals
Strong signals are scheduler-specific regressions for `-mcpu=neoversev2`, compile coverage of the callback path, and any tests that inspect dispatch-scheduler behavior under `AARCH64_EXTRA_TUNE_DISPATCH_SCHED`.
