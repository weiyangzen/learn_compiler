# Research: sources/gcc/gcc/config/nds32/nds32-fp-as-gp.cc

## Purpose
Implements an RTL optimization pass that repurposes the frame-pointer register as a global-pointer-like base register (`fp-as-gp`) when doing so is profitable for NDS32 code-size optimization.

## Important APIs/data structures
- Profitability/support helpers:
  - `nds32_have_prologue_p`
  - `nds32_get_symbol_count`
  - `nds32_fp_as_gp_check_available`
- Pass executor: `nds32_fp_as_gp`
- Pass metadata: `pass_data_nds32_fp_as_gp`
- Pass class/factory:
  - `class pass_nds32_fp_as_gp : public rtl_opt_pass`
  - `make_pass_nds32_fp_as_gp`

## Control flow
- `nds32_have_prologue_p` scans required callee-saved registers and PIC state to predict whether the function already needs a prologue.
- `nds32_get_symbol_count` walks every basic block and instruction, counting symbol-based load/store patterns that could benefit from fp-relative addressing. It only counts `MEM`-based `single_set` symbol accesses relevant to the optimization.
- `nds32_fp_as_gp_check_available` applies a strict eligibility filter. It immediately rejects functions when:
  - `TARGET_FORBID_FP_AS_GP` is set,
  - the function is naked/no-prologue,
  - optimization is not size-focused,
  - a frame pointer is already needed,
  - `FP_REGNUM` is already required as callee-saved,
  - the function is varargs,
  - there is no fallthrough edge into the exit block,
  - there are multiple exits or any basic block is not post-dominated by the unique exit block.
- If eligible, profitability is decided either by `TARGET_FORCE_FP_AS_GP` or by a heuristic threshold based on whether a prologue already exists and whether `TARGET_V3PUSH` compresses save/restore cost. The threshold is then compared against `symbol_count`.
- `nds32_fp_as_gp` computes post-dominators, runs the availability/profitability check, then mutates IRA state by setting or clearing `FP_REGNUM` inside `x_no_unit_alloc_regs`. It also marks the register live when enabled and stores the final decision in `cfun->machine->fp_as_gp_p`.
- The pass gate enables this optimization only for non-Linux ABI, 16-bit targets, and `optimize_size`.

## Dependencies
- Includes IRA internals, dataflow, dominance, RTL, and NDS32 target prototypes.
- Relies on helpers/macros defined elsewhere such as `NDS32_REQUIRED_CALLEE_SAVED_P`, `nds32_symbol_load_store_p`, `nds32_naked_function_p`, `TARGET_FORCE_FP_AS_GP`, and `cfun->machine->fp_as_gp_p`.

## Integration points
- Runs as a machine-dependent RTL pass in the NDS32 backend pipeline.
- Feeds the register allocator by changing whether `FP_REGNUM` is available for this optimization.
- Interacts with later prologue/epilogue emission, which must honor `cfun->machine->fp_as_gp_p` and emit matching directives.

## Risks
- The file explicitly calls its IRA manipulation “a hack”, so it is tightly coupled to GCC internals and potentially fragile across GCC version changes.
- Profitability is heuristic and based largely on symbol-access counts; it may miss secondary effects from register pressure or instruction scheduling.
- The pass requires a single post-dominating exit and rejects infinite loops, so applicability is intentionally conservative.

## Test/build signals
- Size-optimization tests should compare functions with varying counts of symbol-based accesses around the threshold.
- Negative tests should cover varargs, naked functions, multiple exits, no-return functions, and Linux ABI builds.
- Build signal: the pass should register cleanly as an RTL pass and compile against current IRA/dataflow internals.
