# Research: sources/gcc/gcc/config/sh/sh_treg_combine.cc

## Purpose
This file implements an SH RTL pass that rewrites branch-preparation sequences around the T register, either by combining equivalent comparisons across predecessor blocks or by removing redundant T-register stores and extending condition-code liveness directly to the final branch.

## Important APIs/Data Structures
- Pass class `sh_treg_combine` and factory `make_pass_sh_treg_combine`.
- Trace structures `set_of_reg`, `bb_entry`, and `cbranch_trace`, which model comparisons, condition stores, reg-reg copies, and the final conditional branch.
- Rewrite helpers including `record_set_of_reg`, `can_remove_cstore`, `can_remove_comparison`, `can_combine_comparisons`, `can_extend_ccreg_usage`, `try_invert_branch_condition`, `try_combine_comparisons`, and `try_eliminate_cstores`.
- GCC integration points such as `validate_change`, `verify_changes`, `emit_insn_after`, `try_split`, `recog_memoized`, and CFG/dataflow predicates.

## Control Flow
`execute` discovers the fixed CC register, scans each basic block for conditional jumps or conditional set patterns, and hands each candidate to `try_optimize_cbranch`. That routine finds the zero-test immediately before the branch, traces how the tested register was formed in the current or predecessor blocks, classifies normal versus inverted T stores, and chooses a dominating store polarity. It first attempts the stronger transformation: replace the final zero-test with a common comparison and rewrite predecessor blocks to feed operands directly or through logical-not compensation; if that fails, it falls back to deleting only the intermediate stores and optionally inserting T-register inversion instructions. Modified or new instructions can then be split at pass end when requested.

## Dependencies
The pass relies on SH operand predicates (`t_reg_operand`, `negt_reg_operand`), generic RTL emission and recognition, CFG traversal, DF verification, and the SH assumption that `STORE_FLAG_VALUE == 1`. It also depends on canonical branch/test shapes and on the ability to create pseudos for the comparison-combining path.

## Integration Points
This pass is scheduled in the SH RTL pipeline and coordinates with later instruction splitting and dataflow verification. It directly manipulates branch conditions, comparison instructions, and T-register stores produced by earlier expansion/reload phases.

## Risks
The pass encodes many structural assumptions about nearby RTL patterns and predecessor shape, so unusual or partially optimized forms are skipped. Transformations that extend CC liveness or invert branch polarity are correctness-sensitive and rely on note and use-tracing heuristics rather than full SSA-style reasoning. The file also documents unresolved limitations around multiword split tracking, non-adjacent BB handling, and some SH2A-specific inversion choices.

## Test/Build Signals
Successful builds require the pass to match current GCC RTL APIs and SH predicates. Meaningful validation comes from SH tests with merged predecessors, inverted and non-inverted `movt`-style stores, and post-pass dump inspection confirming removed zero-tests or cstores without branch divergence.
