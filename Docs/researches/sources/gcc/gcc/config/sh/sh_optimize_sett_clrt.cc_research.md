# Research: sources/gcc/gcc/config/sh/sh_optimize_sett_clrt.cc

## Purpose
This file implements an SH-specific RTL optimization pass that removes redundant `sett` and `clrt` condition-code writes when control-flow analysis proves the T/CC register already holds the same constant value.

## Important APIs/Data Structures
- Pass class `sh_optimize_sett_clrt : rtl_opt_pass` and factory `make_pass_sh_optimize_sett_clrt`.
- `ccreg_value`, which records the producing instruction, basic block, and known or unknown CC value.
- Core methods: `execute`, `const_setcc_value`, `find_last_ccreg_values`, `sh_cbranch_ccreg_value`, `all_ccreg_values_equal`, and `remove_ccreg_dead_unused_notes`.
- GCC RTL/CFG helpers such as `targetm.fixed_condition_code_regs`, `reg_set_p`, `set_of`, `delete_insn`, edge iterators, and DF liveness queries.

## Control Flow
`execute` obtains the fixed condition-code register from the target, bails out if no suitable CC register exists, then scans basic blocks in reverse looking for constant CC writes. For each candidate `sett`/`clrt`, it recursively walks backward through the current block and predecessor blocks to collect all possible incoming CC values, treating conditional branches as points where the CC value is known on each outgoing edge. If every collected value matches and equals the candidate's constant, the pass deletes the redundant instruction and strips stale `REG_DEAD` or `REG_UNUSED` notes from producers it now extends.

## Dependencies
The pass depends on generic RTL, DF, CFG, and pass-manager headers, plus SH condition-code conventions such as `STORE_FLAG_VALUE == 1`. It assumes the branch pattern shape used by SH conditional branches and uses target hook `fixed_condition_code_regs` rather than hard-coding a register number.

## Integration Points
This pass plugs into the SH RTL pipeline through its factory function. It integrates with dataflow/liveness maintenance by removing notes and requires the surrounding pass scheduling to provide stable CFG and branch forms.

## Risks
The recursive predecessor walk can revisit blocks and does not memoize results, so compile-time cost can rise on larger CFGs. The pass only supports narrow branch/setcc forms and aborts on complex edges or unsupported `STORE_FLAG_VALUE`, which limits portability even within SH variants. Incorrect note removal or mistaken CC equivalence would silently change branch behavior.

## Test/Build Signals
Build success requires the pass to compile against GCC RTL APIs and SH target hooks. Runtime validation comes from SH codegen tests involving `sett`/`clrt`, CFGs with predecessor merges and loops, and dump-file inspection showing deleted redundant CC writes without branch miscompiles.
