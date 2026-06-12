# Research: sources/gcc/gcc/tree-ssa-phiprop.cc

## Purpose

`tree-ssa-phiprop.cc` implements GCC's `phiprop` GIMPLE SSA pass. Its job is to propagate indirect loads backward through pointer PHIs so later passes can optimize values instead of addresses. The canonical rewrite is from `p = PHI<&a, &b>; x = *p;` into `x = PHI<a, b>;`, but the implementation also handles PHIs whose incoming values were themselves produced by earlier PHI-driven dereference rewrites.

## Important APIs and Data Structures

- `struct phiprop_d { tree value; tree vuse; }`: per-SSA-name cache recording a previously materialized dereference result and the virtual use that made it valid. This lets dominated blocks reuse earlier PHI-propagated loads instead of reinserting equivalent work.
- `phiprop_insert_phi(...)`: core builder that inserts edge loads and, when the original load result is an SSA name, creates a replacement PHI in the join block. It uses `create_phi_node`, `add_phi_arg`, `gsi_insert_on_edge`, `gimple_build_assign`, `update_stmt`, and marks the original PHI result for later DCE.
- `can_handle_load(...)`: alias and memory-order gatekeeper. It inspects the load's `VUSE`, the block virtual PHI, common incoming `VUSE`s, same-block clobbers, and aggregate-copy restrictions to decide whether the load can be legally moved to predecessor edges.
- `propagate_with_phi(...)`: main pattern matcher and transformer for one PHI. It validates that the PHI represents pointers to loadable values, chases copy chains, searches immediate uses for dereferences, and rewrites loads into edge-inserted loads plus a value PHI.
- `chk_uses(...)`: callback used for aggregate-copy cases to ensure the rewritten destination indices are available at the insertion point.
- Pass wrapper: `pass_phiprop`, gated by `flag_tree_phiprop`, requiring `PROP_cfg | PROP_ssa`, and returning `TODO_update_ssa_only_virtuals` when it changed virtual SSA form.

## Control Flow

`pass_phiprop::execute` computes dominators, allocates a `phiprop_d` array sized to `num_ssa_names`, and walks dominated basic blocks in preorder starting from the function entry successor. It skips blocks with abnormal predecessors because the pass moves loads onto incoming edges.

For each block, it fetches the block virtual PHI with `get_virtual_phi` and scans all PHIs through `propagate_with_phi`. That routine:

- Rejects non-pointer PHIs and BLKmode/non-register pointee types.
- Verifies every PHI argument can be reduced either to an `ADDR_EXPR` or to an already-known propagated dereference in `phivn`.
- Tracks whether dereferencing any incoming object could trap and whether all reused propagated values agree on the incoming `VUSE`.
- Follows single-use SSA copies from the PHI result to find real dereference users.
- Examines each immediate use and accepts only plain `MEM_REF` loads at zero offset, with compatible types, no volatility, and no internal exception behavior.
- Uses `can_handle_load` to prove that moving the load across edges does not cross interfering stores.
- Defers potentially speculative rewrites unless post-dominance and loop-shape checks show every relevant path dereferences the value.
- For aggregate copies, emits edge copies only when the destination is available on all incoming edges and no intervening aliasing reads invalidate motion.
- For the first accepted scalar load, calls `phiprop_insert_phi`, removes the original load, and records the new value/VUSE pair in `phivn`.
- For later compatible loads, simply replaces the RHS with the inserted PHI result.

After the dominator walk, the pass commits edge insertions with `gsi_commit_edge_inserts` and runs `simple_dce_from_worklist` on names marked dead by the rewrite.

## Dependencies

- GIMPLE/SSA infrastructure: `gimple`, `gphi`, `gassign`, `gimple_stmt_iterator`, `imm_use_iterator`, `SSA_NAME_DEF_STMT`, `create_phi_node`, `add_phi_arg`, `update_stmt`.
- CFG and dominance analysis: `basic_block`, `edge`, `calculate_dominance_info`, `dominated_by_p`, `get_all_dominated_blocks`, `get_virtual_phi`.
- Memory SSA and alias reasoning: `gimple_vuse`, `gimple_vdef`, `stmt_may_clobber_ref_p_1`, `ao_ref_init`, `unlink_stmt_vdef`.
- Cleanup and maintenance: `gsi_insert_on_edge`, `gsi_commit_edge_inserts`, `simple_dce_from_worklist`, `TODO_update_ssa_only_virtuals`.

## Integration Points

- The file's opening comment explicitly positions this pass as a feeder for later PHI optimization. Its output is meant to expose value PHIs that `tree-ssa-phiopt.cc` can fold into min/max, straight-line selects, or other conditional simplifications.
- It cooperates with GCC's virtual SSA updater rather than fully rebuilding all SSA state itself; only virtual SSA updates are requested after transformation.
- It relies on existing dominator and post-dominator services from the middle end and on standard edge-insertion machinery shared with other CFG-transforming passes.

## Risks

- Memory-order correctness is the central risk. The pass moves loads earlier, so `can_handle_load` and the aggregate-copy path are intentionally conservative around `VUSE`s, same-block stores, clobbers, and aliasing reads.
- Speculation risk exists for trapping dereferences and aggregate copies. The pass mitigates this with post-dominance checks and by rejecting volatile or potentially throwing loads.
- Reuse via `phivn` depends on matching `VUSE`s. If the incoming virtual state diverges, reuse is rejected instead of guessed.
- The implementation assumes certain PHI/copy shapes. Non-single-use copy chains, abnormal predecessors, unsupported aggregates, or irreducible loop interactions all block optimization rather than attempting a partial rewrite.

## Test/Build Signals

- The pass is compiled into GCC's tree optimizer pipeline and registered as `"phiprop"` through `make_pass_phiprop`.
- Runtime enablement is controlled by `flag_tree_phiprop`.
- Successful rewrites leave observable maintenance signals: committed edge inserts, `simple_dce_from_worklist` cleanup, and a `TODO_update_ssa_only_virtuals` return value.
- Detailed dump hooks are present throughout `phiprop_insert_phi` and `propagate_with_phi`, so GCC dump files can confirm inserted edge loads, replacement PHIs, and reuse of earlier propagated dereferences.
