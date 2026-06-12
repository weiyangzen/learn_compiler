# Research: sources/gcc/gcc/cfgcleanup.cc

## Purpose
`cfgcleanup.cc` implements RTL CFG optimization and normalization. Its main entry point, `cleanup_cfg`, iteratively removes unreachable blocks, forwards edges through trivial blocks, threads conditionals through noop-like blocks, cross-jumps equivalent tails, simplifies jump-around-jump patterns, merges compatible blocks, and cleans dead jump-table artifacts.

## Important APIs/Data Structures
- Global cleanup state:
  - `first_pass`: enables more aggressive opportunities during the first optimization loop.
  - `crossjumps_occurred`: records whether tail merging happened in the latest pass.
  - `block_was_dirty`: signals that stale liveness/dataflow prevented some transformations.
- Local structural helpers:
  - `notice_new_block`, `update_forwarder_flag`.
  - `try_simplify_condjump`, `try_forward_edges`, `thread_jump`.
  - `merge_blocks_move_predecessor_nojumps`, `merge_blocks_move_successor_nojumps`, `merge_blocks_move`.
- Matching/equivalence helpers:
  - `mark_effect`, `mentions_nonequal_regs` for jump threading proofs.
  - `merge_memattrs`, `values_equal_p`, `can_replace_by`, `merge_dir`.
  - `old_insns_match_p`, `insns_have_identical_cfa_notes`, `merge_notes`.
  - `flow_find_cross_jump`, `flow_find_head_matching_sequence`, `outgoing_edges_match`.
- Public cleanup hooks:
  - `bb_is_just_return`, `delete_unreachable_blocks`, `delete_dead_jumptables`, `cleanup_cfg`.

## Control Flow
- `cleanup_cfg` is the fixed-point driver. It repeatedly runs cleanup sub-optimizations until no further structural change is found, using mode flags to gate expensive transformations, threading, or post-regstack constraints.
- `try_simplify_condjump` detects a conditional branch whose fallthrough block is a trivial forwarder containing only an unconditional jump. It inverts the original branch, redirects edges while preserving profile data, deletes the jump-only block, and tidies fallthrough edges.
- `try_forward_edges` walks each successor edge of a block and follows chains of forwarder blocks. If mode allows, it also attempts conditional threading via `thread_jump`, which proves a target block is semantically noop along a specific incoming edge and can be bypassed safely.
- `thread_jump` is deliberately conservative. It only handles two-way conditional branches, rejects side effects, uses `cselib` to track equivalent values, and tracks registers that have become unequal. If the second block’s condition is dominated by the first and no unequal registers leak into it, the function returns the uniquely implied outgoing edge.
- Block merging can happen directly on fallthrough edges or by moving predecessor/successor blocks when expensive code motion is allowed and hot/cold partitioning constraints permit it.
- Cross-jumping relies on instruction-equivalence machinery:
  - `old_insns_match_p` compares instruction kind, frame/CFA notes, EH regions, stack effects, sanitizer-sensitive calls, and optionally one-way replaceability for equal-value sets.
  - `flow_find_cross_jump` searches backward for a maximal common suffix, optionally following fallthrough into predecessor blocks when replacement direction allows it.
  - `flow_find_head_matching_sequence` searches forward for a common prefix while respecting EH-edge compatibility.
  - `outgoing_edges_match` checks that successor structure and branch semantics remain equivalent if control flow is commoned.
- `delete_unreachable_blocks` removes blocks not reachable from entry and repairs CFG/notes afterward.
- `delete_dead_jumptables` removes jump tables whose labels are no longer referenced by live control flow.

## Dependencies
- RTL, target, and dataflow subsystems: `rtl.h`, `emit-rtl.h`, `df.h`, `cselib.h`, `rtl-iter.h`, `regs.h`, `function-abi.h`.
- CFG analysis/build support from `cfganal.h`, `cfgbuild.h`, `cfgrtl.h`, `cfgloop.h`, and `cfghooks.h`.
- Optimization/diagnostic support from `tree-pass.h`, `dbgcnt.h`, `dce.h`, and target configuration headers.
- Partitioning, profiling, and reload state are consulted through globals such as `reload_completed`, `optimize`, `crtl->has_bb_partition`, and branch probability metadata.

## Integration Points
- This file is the central RTL CFG cleanup pass used after transformations that perturb control flow, branch structure, or block layout.
- It depends on accurate CFG build/repair from `cfgbuild.cc`, and in turn downstream passes depend on it to remove forwarders, dead blocks, and duplicated code tails.
- Cross-jump and head-match helpers can be reused by other RTL transformations that need precise equivalence checks.
- Interaction with dataflow is explicit: stale liveness can block transformations, and the pass may request renewed `df_analyze` opportunities through `block_was_dirty`.

## Risks
- Many optimizations are correctness-sensitive and intentionally conservative. Relaxing checks around CFA notes, EH regions, sanitizer reporting calls, or stack-register death notes could silently miscompile or corrupt debug/unwind state.
- Profile preservation is nontrivial; edge forwarding and threading update counts and branch probability notes incrementally, so bugs can degrade later heuristics even if control flow remains semantically correct.
- Hot/cold partitioning and crossing-edge constraints limit legal rewrites after reload. Ignoring those checks can force invalid jump forms.
- The pass mutates both CFG and RTL instruction order. Block moves and merges can invalidate cached block pointers, edge identities, and lexical-note assumptions held by callers.
- Threading relies on current value-tracking and limited side-effect reasoning. The implementation explicitly rejects cases it cannot prove, so missed optimization is preferable to unsound rewriting.

## Test/Build Signals
- The file contains extensive `gcc_assert` checks, dump logging, and comments tied to concrete backend constraints, implying wide regression coverage in checking and optimized builds.
- Special cases for AddressSanitizer builtins, shrink-wrapping, stack-register machines, TM notes, and hot/cold partitioning indicate this pass is exercised across many target and feature configurations.
- `cleanup_cfg` is described as the main entry point and aggregates several classic RTL optimizations, so failures here would surface broadly in compile tests, profile-sensitive tests, and debug-info/unwind tests.
