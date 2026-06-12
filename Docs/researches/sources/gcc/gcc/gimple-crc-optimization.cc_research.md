# Research: sources/gcc/gcc/gimple-crc-optimization.cc

## Purpose
This file implements a GIMPLE optimization pass that recognizes naive CRC loops and replaces them with dedicated internal-function calls (`IFN_CRC` or `IFN_CRC_REV`). The pass combines structural loop pattern matching with symbolic verification so it only rewrites loops that it can prove compute a CRC.

## Important APIs/Data Structures
- `class crc_optimization`: pass-local state machine holding visited SSA versions, candidate loop state, detected CRC/data PHIs, loop pointer, polynomial, and bit-direction mode.
- Key recognizers:
  - `loop_may_calculate_crc`
  - `xor_calculates_crc`
  - `crc_cond`
  - `is_crc_satisfiable_cond`
  - `find_shift_before_xor`
  - `find_shift_after_xor`
  - `set_defs`
  - `set_crc_and_data_phi`
- Verification and rewrite helpers:
  - `loop_calculates_crc`
  - `validate_crc_and_data`
  - `construct_constant_polynomial`
  - `get_output_phi`
  - `optimize_crc_loop`
- External analysis/runtime helpers:
  - `crc_symbolic_execution`
  - `state::create_lfsr`
  - `all_states_match_lfsr`
  - loop utilities such as `loops_list`, `single_exit`, `loop_preheader_edge`, `loop_latch_edge`.

## Control Flow
`execute(function *)` is the top-level driver. It skips functions without meaningful loops, then iterates innermost loops.

For each loop:
1. `loop_may_calculate_crc` performs cheap structural filtering:
   - acceptable iteration counts,
   - limited conditional complexity,
   - XOR/shift/control dependencies consistent with CRC code.
2. The pass locates the exit PHI with `get_output_phi`, normalizes CRC/data PHIs with `swap_crc_and_data_if_needed`, checks output consistency with `is_output_crc`, and validates data widths with `validate_crc_and_data`.
3. It symbolically extracts the polynomial from the loop via `crc_symbolic_execution::extract_polynomial`.
4. `loop_calculates_crc` creates an LFSR model and symbolically executes loop iterations, comparing resulting states against the model to prove correctness.
5. If verification succeeds, `optimize_crc_loop` inserts a call to `IFN_CRC` or `IFN_CRC_REV`, wires its result into the exit PHI result, removes the old output PHI, and forces the original loop exit condition false so the old loop body becomes dead.

## Dependencies
- Loop and SSA infrastructure: `tree-cfg.h`, `cfgloop.h`, `ssa.h`, `gimple-iterator.h`.
- Scalar evolution and predictability: `tree-scalar-evolution.h`, `predict.h`.
- CRC-specific verification machinery: `crc-verification.h`.
- Internal function machinery: `internal-fn.h`.
- Pass framework: `tree-pass.h`.

## Integration Points
- Exposed as the `"crc"` GIMPLE pass through `make_pass_crc_optimization`.
- Gated by `flag_optimize_crc`.
- Uses GCC dump infrastructure heavily for traceability during recognition and proof failures.
- The rewrite relies on target support checks through `direct_internal_fn_supported_p`, especially when optimizing for size versus speed.
- Leaves cleanup of dead loop code to later passes after it neutralizes the loop exit condition.

## Risks
- Recognition is intentionally narrow: loops with extra conditions, non-canonical data flow, or atypical CRC formulations may be missed.
- The transformation rewires control/data flow aggressively; mistakes in PHI selection or width validation would be correctness bugs, not just missed optimizations.
- The pass mutates the loop by inserting an internal call and falsifying the exit condition, so it depends on later cleanup passes and valid CFG/SSA update behavior.
- It only supports cases where CRC width is at least the data width implied by iteration count; broader CRC idioms are rejected.

## Test/Build Signals
- Pass prerequisites are `PROP_cfg | PROP_ssa`.
- Good tests should cover forward and reversed CRCs, loops with and without explicit data PHIs, unsupported target cases, size-optimization gating, and negative cases that resemble CRCs but fail verification.
- Dump output provides strong debugging signals: inability to create the LFSR, polynomial extraction failures, or state mismatches clearly explain why a loop was not rewritten.
