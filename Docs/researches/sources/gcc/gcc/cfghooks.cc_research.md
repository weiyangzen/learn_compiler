# Research: sources/gcc/gcc/cfghooks.cc

## Purpose
`cfghooks.cc` is the implementation side of GCC's representation-neutral CFG manipulation layer. It owns the active `cfg_hooks` pointer, dispatches high-level CFG operations to IR-specific hook tables, and wraps those operations with shared bookkeeping for dominators, loop metadata, edge/profile maintenance, and verification. In practice, this file is the glue between generic control-flow transforms and concrete GIMPLE/RTL CFG backends.

## Important APIs/Data Structures
- `static const struct cfg_hooks *cfg_hooks`: process-global pointer to the currently active hook table.
- `rtl_register_cfg_hooks`, `cfg_layout_rtl_register_cfg_hooks`, `gimple_register_cfg_hooks`, `get_cfg_hooks`, `set_cfg_hooks`, `current_ir_type`: lifecycle and query APIs for selecting the active CFG backend.
- `verify_flow_info`, `dump_bb`, `dump_bb_for_graph`, `dump_bb_as_sarif_properties`, `dump_flow_info`: generic verification and diagnostic dumping entry points.
- Edge/block mutation wrappers: `redirect_edge_and_branch`, `redirect_edge_and_branch_force`, `redirect_edge_succ_nodup`, `remove_branch`, `remove_edge`, `split_block`, `split_edge`, `create_basic_block`, `create_empty_bb`, `merge_blocks`, `make_forwarder_block`, `force_nonfallthru`, `duplicate_block`, `copy_bbs`.
- Loop-versioning helpers delegated through hooks: `cfg_hook_duplicate_loop_body_to_header_edge`, `lv_flush_pending_stmts`, `extract_cond_bb_edges`, `lv_adjust_loop_header_phi`, `lv_add_condition_to_bb`.
- `profile_record` support via `profile_record_check_consistency` and `profile_record_account_profile`.
- `copy_bb_data`: optional duplication context carrying a dependence-clique remap map across duplicated BBs.

## Control Flow
- Hook selection is explicit: frontends/passes call one of the register functions, which updates the global `cfg_hooks` pointer used by all later wrappers.
- `verify_flow_info` is the main invariant checker. It scans the block chain, validates `prev_bb` links and block numbering, checks successor and predecessor vectors, verifies profile counts/probabilities, computes an edge checksum per destination BB, then delegates to the IR-specific verifier hook. Any accumulated error ends in `internal_error`.
- CFG mutation wrappers follow a consistent pattern:
  - Validate hook availability for the current IR.
  - Call the IR-specific primitive.
  - Repair generic state such as dominators, loop exit caches (`rescan_loop_exit`), loop membership, latch/header identities, profile counts, and duplicated-edge merging.
- Structural operations are loop-aware. `split_block`, `split_edge`, `merge_blocks`, `make_forwarder_block`, `force_nonfallthru`, and `duplicate_block` all update `current_loops` metadata when loop information exists.
- Bulk duplication uses `copy_bbs`: mark source BBs with `BB_DUPLICATED`, clone them via `duplicate_block`, update dominators if requested, redirect copied internal edges to copied destinations, map requested special edges, then clear duplication marks.
- Profile accounting is split into two passes:
  - `profile_record_check_consistency` scans outgoing probabilities and incoming counts for mismatches.
  - `profile_record_account_profile` delegates per-BB accounting to the active hook table.

## Dependencies
- Depends directly on [`sources/gcc/gcc/cfghooks.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfghooks.h), [`sources/gcc/gcc/cfgloop.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfgloop.h), dominator/cfg utilities from `cfganal.h`, profile types from `profile.h`/`sreal.h`, and tree/RTL headers because the wrappers are shared by both IR families.
- Uses SARIF and pretty-printer support for CFG diagnostics.
- Relies on global compiler state such as `cfun`, `current_loops`, dominator availability, `dump_file`, and `dump_flags`.

## Integration Points
- Serves as the main abstraction boundary between generic transforms and the hook tables declared in [`sources/gcc/gcc/cfghooks.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfghooks.h).
- Coordinates tightly with loop infrastructure in [`sources/gcc/gcc/cfgloop.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfgloop.cc) through `rescan_loop_exit`, `add_bb_to_loop`, `remove_bb_from_loops`, `mark_loop_for_removal`, and `find_common_loop`.
- Supports loop transformation code in [`sources/gcc/gcc/cfgloopmanip.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfgloopmanip.cc), especially duplication and versioning.
- Feeds pass-level profile consistency reporting in `passes.cc` through the `profile_record_*` helpers.

## Risks
- The file centralizes state repair after CFG mutation; missing one repair path can silently corrupt loop trees, dominators, or edge/profile metadata.
- Many wrappers assume the current hook implements a capability and hard-fail with `internal_error` if not, so backend hook coverage is critical.
- Incremental dominator updates are local and operation-specific; incorrect assumptions around `set_immediate_dominator` or `redirect_immediate_dominators` can produce subtle invalid dominance state.
- Loop updates are opportunistic and conditional on `current_loops`; calling these wrappers in partially initialized loop states can defer required fixups.
- Profile merging and scaling logic prefers preserving "better" counts, but inconsistent source counts can still propagate stale heuristics.

## Test/Build Signals
- `verify_flow_info` is the primary runtime signal for correctness when `flag_checking` is enabled.
- `dump_flow_info`, `dump_bb`, graph dumps, and SARIF property emission provide inspection/debugging signals for CFG shape and counts.
- `profile_record_check_consistency` exposes probability/count mismatch metrics used by pass accounting.
- Successful use by loop transforms is indirectly validated when downstream loop verification (`verify_loop_structure`) and dominator verification continue to pass after CFG edits.
