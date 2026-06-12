# Research: sources/gcc/gcc/config/riscv/riscv-bclr-lowest-set-bit.cc

## Purpose
Adds a small RTL optimization pass that recognizes `x & (x - 1)` idioms and rewrites them into a cheaper `ctz + bclr`-style sequence when a compatible `ctz(x)` exists nearby.

## Important APIs/data structures
- `pass_data_bclr_lowest_set_bit`.
- `class pass_bclr_lowest_set_bit`.
- Search helpers `find_prior_ctz` and `find_later_ctz`.
- Factory `make_pass_bclr_lowest_set_bit`.

## Control flow
The pass gates on `TARGET_ZBB && TARGET_ZBS && optimize > 0`. It scans each basic block looking for a decrement followed by an AND that matches `x & (x - 1)`. It then searches backward or forward within a bounded window for a safe `CTZ` of the same value. If a prior CTZ exists, it rewrites the AND in place; if only a later CTZ exists, it moves/re-emits the CTZ and then emits a new optimized instruction sequence.

## Dependencies
Depends on generic RTL utilities (`single_set`, `reg_set_between_p`, `reg_used_between_p`, `df_insn_rescan`) and on RISC-V availability macros for the required extensions.

## Integration points
This pass exists because neither GIMPLE costing, combine, nor peepholes reliably catch the optimization. It complements the backend’s bit-manip lowering after normal instruction selection.

## Risks
The forward-search case is explicitly marked with `XXX FIXME` around move safety. That makes scheduling/dataflow interaction the highest-risk area, especially when reordering a later CTZ. The optimization is also window-limited and intentionally heuristic.

## Test/build signals
No self-tests live in the file. Validation should include RTL/asm checks for recognized idioms and negative tests ensuring the transform does not fire when defs/uses are unsafe.
