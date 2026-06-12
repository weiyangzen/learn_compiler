# Research: sources/gcc/gcc/adjust-alignment.cc

## Purpose
This file defines a simple GIMPLE pass that updates local variable alignment according to `LOCAL_DECL_ALIGNMENT`, without touching globals or hard-register variables.

## Important APIs/data structures
- `pass_data_adjust_alignment` describes the pass metadata.
- `pass_adjust_alignment` subclasses `gimple_opt_pass` and overrides `execute`.
- Factory `make_pass_adjust_alignment` constructs the pass for the pass manager.

## Control flow
- `execute(function *fun)` iterates `FOR_EACH_LOCAL_DECL`.
- It skips static locals (`is_global_var`) and hard register vars (`DECL_HARD_REGISTER`).
- For remaining locals it reads `LOCAL_DECL_ALIGNMENT`, asserts alignment does not decrease, and applies it with `SET_DECL_ALIGN`.
- The pass returns `0`, signaling no special follow-up actions.

## Dependencies
- Includes core GCC middle-end headers: `backend.h`, `target.h`, `tree.h`, `tree-pass.h`, `memmodel.h`, and `tm_p.h`.
- Relies on target/backend-provided `LOCAL_DECL_ALIGNMENT`.

## Integration points
- Registers as pass name `adjust_alignment`, so it can be scheduled in GCC's pass pipeline.
- Affects stack/local object layout decisions before later code generation stages consume declaration alignment.

## Risks
- The pass trusts `LOCAL_DECL_ALIGNMENT`; target hooks returning inconsistent values could perturb ABI or stack layout.
- It never decreases alignment and asserts the property, so bad target data becomes a compiler abort instead of a silent fallback.

## Test/build signals
- Successful compiler build and pass registration are the immediate signals.
- Useful validation would be target-specific tests checking stack object alignment or generated code for affected locals; none are embedded here.
