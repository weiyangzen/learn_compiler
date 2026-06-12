# Research: sources/gcc/gcc/config/riscv/riscv-sr.cc

## Purpose
This file implements a post-expand optimization for code generated with `-msave-restore`. It recognizes simple functions where calls to the out-of-line save/restore stubs are unnecessary and removes them, often by converting the last call in the function into a sibling call.

## Important APIs/Data Structures
- Pattern matchers:
  - `riscv_sr_match_prologue`
  - `riscv_sr_match_epilogue`
  - `check_for_no_return_call`
- Main transform:
  - `riscv_remove_unneeded_save_restore_calls()`
- Key RTL concepts:
  - notes such as `NOTE_INSN_PROLOGUE_END` and `NOTE_INSN_EPILOGUE_BEG`
  - instruction codes `CODE_FOR_gpr_save`, `CODE_FOR_gpr_restore`, and `CODE_FOR_gpr_restore_return`
  - dataflow use analysis via `df_analyze`

## Control Flow
The main routine first bails out if stack-passed arguments are present, then matches a very specific save-stub prologue and restore-stub epilogue. If no epilogue matches, it checks a special case where the prologue is followed by a no-return call and removes only the prologue. Otherwise it analyzes the function body to ensure only caller-saved registers are used, only one epilogue exists, and at most one call appears. If the final instruction before the epilogue is that one call, the pass rebuilds it as a sibling call, removes the save/restore scaffolding, and leaves the function as a direct tail call sequence.

## Dependencies
The file depends on RTL, CFG, dataflow, hard-register-set logic, calling-sequence generators such as `gen_sibcall_internal`, and target calling-convention helpers like `get_riscv_cc`.

## Integration Points
- Intended to be called from `riscv_reorg` when `TARGET_SAVE_RESTORE` is active.
- Interacts with prologue/epilogue instruction patterns emitted elsewhere in the backend.

## Risks
The optimization is intentionally conservative and highly shape-dependent. Any change in prologue or epilogue RTL patterns can disable it. Because it rewrites calls into sibling calls and deletes stack-management scaffolding, incorrect matching would be catastrophic. The early bail-out on stack arguments shows the authors are explicitly avoiding unsafe stack-size adjustments.

## Test/Build Signals
There are no selftests in this file. Relevant signals are save/restore codegen diffs, tail-call formation on `-msave-restore` functions, and RTL dump traces printed to `dump_file` when the optimization evaluates or succeeds.
