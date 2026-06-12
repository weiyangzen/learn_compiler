# Research: sources/gcc/gcc/dojump.h

## Purpose
`dojump.h` exports the RTL jump-expansion interface implemented in `dojump.cc`. It declares stack-adjustment helpers, comparison splitting, and the public entry points used by other expression-expansion code to emit conditional branches.

## Important APIs/Data Structures
- Stack-adjust lifecycle functions: `init_pending_stack_adjust`, `discard_pending_stack_adjust`, `clear_pending_stack_adjust`, and `do_pending_stack_adjust`.
- `saved_pending_stack_adjust` stores `x_pending_stack_adjust` and `x_stack_pointer_delta` for save/restore around speculative code generation.
- Save/restore entry points: `save_pending_stack_adjust` and `restore_pending_stack_adjust`.
- Jump emission APIs: `jumpif`, `jumpifnot`, `jumpif_1`, `jumpifnot_1`.
- Compare-level APIs: `split_comparison` and the two overloads of `do_compare_rtx_and_jump`.

## Control Flow
- The header itself contains declarations only.
- Typical use is: caller preserves pending-stack state if it may discard generated RTL, then calls `jumpif` or `do_compare_rtx_and_jump`, and finally restores or flushes pending stack adjustments as needed.
- The overload set on `do_compare_rtx_and_jump` supports callers that either do or do not need to preserve the original tree node alongside the RTL operands.

## Dependencies
- Depends on GCC core types such as `tree`, `rtx`, `rtx_code_label`, `machine_mode`, and `profile_probability`.
- Uses `poly_int64` in `saved_pending_stack_adjust`, tying the header to GCC's polymorphic integer machinery.

## Integration Points
- Included by expression expansion code that needs to branch on trees or RTL values.
- The save/restore helper struct is specifically designed for callers that may emit and then delete speculative instruction sequences.
- The interface exposes both tree-level and RTL-level branching, making it a boundary header between generic expansion and lower-level branch emission.

## Risks
- Because the header exposes mutable global-stack-adjust behavior indirectly, misuse by callers can leave pending pops or stack deltas inconsistent.
- The overloaded compare API is easy to call incorrectly if the tree operand is required for diagnostics or expansion context but omitted.

## Test/Build Signals
- No tests live in this header.
- It is a stable build contract for RTL expansion code; signature changes ripple broadly through the backend and should be caught at compile time.
