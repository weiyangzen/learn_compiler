# Research: sources/gcc/gcc/auto-inc-dec.cc

## Purpose
`auto-inc-dec.cc` implements the RTL optimization pass that discovers ordinary add/inc pointer-update patterns and rewrites them into target-supported auto-increment or auto-decrement memory addressing modes. The pass reduces explicit address arithmetic around memory references when dataflow safety and target addressing capabilities make the transformation profitable.

## Important APIs/data structures
- Pattern classification enums drive the whole pass: `form` describes where the update occurs relative to the memory reference, `inc_state` classifies the update amount or register shape, and `gen_form` names the target auto-inc/modify form to generate.
- `decision_table[INC_last][INC_last][FORM_last]` is initialized by `init_decision_table()` using target macros such as `HAVE_PRE_INCREMENT`, `HAVE_POST_MODIFY_DISP`, and `HAVE_PRE_MODIFY_REG`. It maps `(increment kind, memory-offset kind, relative form)` to a concrete generated addressing mode.
- `inc_insn` and `mem_insn` are static parse-result records that hold the currently analyzed increment instruction and memory reference: source insn, parsed operands, const/register classification, and normalized offset state.
- Per-register dataflow caches `reg_next_debug_use`, `reg_next_use`, `reg_next_inc_use`, and `reg_next_def` summarize the next interesting reference in the current basic block while scanning backward.
- Core transformation helpers are `parse_add_or_inc()`, `find_address()`, `find_mem()`, `find_inc()`, `try_merge()`, `attempt_change()`, and `merge_in_block()`.
- The pass is exposed through `pass_inc_dec`, `pass_data_inc_dec`, and `make_pass_inc_dec()`.

## Control flow
- `pass_inc_dec::execute()` is the pass entry point. It checks the target/runtime gate, initializes `decision_table` once, creates a temporary `MEM` for cost modeling, enables and analyzes DF, allocates the per-register tracking arrays, then walks each basic block with `merge_in_block()`.
- `merge_in_block()` scans each block in reverse. Reverse order makes "next use/next def" caches easy to maintain as simple arrays keyed by register number. Debug bind insns are tracked separately so value-tracking updates can preserve debug information after transformations.
- When an insn parses as an add/inc via `parse_add_or_inc(insn, true)`, the pass looks forward logically using cached "next use" entries to find a compatible memory reference, checks def/use-clear conditions, and then tries to match the memory address with `find_address()` before calling `try_merge()`.
- When an insn is not itself an add/inc, `find_mem()` recursively searches its RTL pattern for memory references that might combine with a later increment. For each candidate memory address, `find_inc()` locates the next increment/add use of the base register and validates special cases such as two-register addresses, post-add forms, and constant/sign relationships.
- `try_merge()` classifies the candidate using `set_inc_state()` and the precomputed `decision_table`, rejects stack-pointer updates and dead-result cases, then constructs the specific RTL auto-inc form (`PRE_INC`, `POST_DEC`, `PRE_MODIFY`, `POST_MODIFY`, etc.) and hands it to `attempt_change()`.
- `attempt_change()` performs cost modeling, validates the modified memory address, inserts any compensating move insns needed for `FORM_PRE_ADD` or `FORM_POST_ADD`, moves dead notes, updates debug propagation, repairs the cached next-use/next-def arrays, deletes the original increment instruction, and adds a `REG_INC` note to the rewritten memory insn.
- If any transformations succeed in a block, `merge_in_block()` clears the cached arrays, recomputes LUIDs with `df_recompute_luids(bb)`, and recursively reprocesses the block to catch newly exposed opportunities.

## Dependencies
- RTL/backend infrastructure: `rtl.h`, `backend.h`, `emit-rtl.h`, `recog.h`, `cfgrtl.h`, `print-rtl.h`.
- Dataflow and pass framework: `df.h`, `tree-pass.h`, `dbgcnt.h`, `valtrack.h`.
- Target capability and mode information: `target.h`, `insn-config.h`, `memmodel.h`.
- Miscellaneous middle-end support: `predict.h`, `expr.h`, and tree/core type headers used by the pass framework and shared GCC utilities.

## Integration points
- The pass is integrated as an RTL pass named `auto_inc_dec`; the gate requires `AUTO_INC_DEC`, `optimize > 0`, and `flag_auto_inc_dec`.
- It relies on target backend configuration via `HAVE_*` addressing-mode macros and address-space mode queries through `targetm.addr_space.address_mode(as)`.
- It depends on DF infrastructure for reaching-use/def ordering (`DF_INSN_LUID`, `FOR_EACH_INSN_DEF`, `FOR_EACH_INSN_INFO_USE`, `FOR_EACH_INSN_INFO_DEF`) and requests `TODO_df_finish` after execution.
- Debug info preservation integrates with value tracking through `propagate_for_debug()` and with RTL notes through `REG_DEAD` movement and emitted `REG_INC` annotations.
- Profitability hooks into generic RTL costing through `set_src_cost()`, `set_rtx_cost()`, and `seq_cost()`.

## Risks
- The transformation is heavily dependent on precise RTL and DF invariants. Stale LUIDs, missed debug uses, or incomplete next-use cache updates can cause silent miscompilations or broken debug info.
- The pattern matcher intentionally handles many asymmetric and special cases, including operand swapping and `reg0` fallback matching for constant adds. This breadth makes regressions likely when adding new address forms or modifying parse rules.
- Cost modeling assumes compensating moves are often removable later; that heuristic could be wrong on some targets, leading to pessimization if target cost hooks or combine passes do not clean up as expected.
- The pass explicitly avoids stack-pointer and frame-pointer auto-inc forms and skips jumps under LRA because of known issues. Those exclusions are correctness safeguards; removing or weakening them would be risky.
- Because global static parse/result structs are reused across helper calls, any future refactor toward concurrency or re-entrancy would require care.

## Test/build signals
- The file contains numerous `gcc_assert` checks around move insertion, debug-use assumptions, and parse invariants, indicating strong dependence on checking builds.
- Dump support is pervasive through `dump_file`, `dump_insn_slim()`, and explicit failure/success traces, which is useful for RTL pass debugging and testsuite triage.
- `dbg_cnt(auto_inc_dec)` provides a controlled kill switch for selective testing of transformation opportunities.
- The pass requests `df_note_add_problem()`, `df_analyze()`, and finishes with `TODO_df_finish`, making it tightly coupled to a successful DF pipeline during build and bootstrap testing.
