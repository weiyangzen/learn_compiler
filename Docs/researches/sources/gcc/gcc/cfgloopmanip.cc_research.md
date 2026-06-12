# Research: sources/gcc/gcc/cfgloopmanip.cc

## Purpose
`cfgloopmanip.cc` implements structural loop transformations and loop-aware CFG rewrites. It is the operational layer that removes dominated paths, repairs loop placement after CFG edits, creates synthetic if/loop regions, scales loop profiles, duplicates loop bodies for peeling/unrolling/versioning, creates preheaders/simple latches, and tears down loops via unlooping.

## Important APIs/Data Structures
- Removal/repair helpers: `remove_path`, `unloop`, `fix_bb_placements`, `fix_loop_placements`, `place_new_loop`, `add_loop`.
- Profile repair helpers: `scale_loop_frequencies`, `scale_dominated_blocks_in_loop`, `update_loop_exit_probability_scale_dom_bbs`, `scale_loop_profile`.
- Synthetic CFG builders: `create_empty_if_region_on_edge`, `create_empty_loop_on_edge`, `create_preheader`, `create_preheaders`, `force_single_succ_latches`.
- Duplication/versioning helpers: `copy_loop_info`, `duplicate_loop`, `duplicate_subloops`, `can_duplicate_loop_p`, `duplicate_loop_body_to_header_edge`, `loop_version`.
- Local static helpers include `find_path`, `fix_bb_placement`, `update_dominators_in_loop`, `loop_redirect_edge`, and various forwarder predicates.

## Control Flow
- Path removal is a representative transformation:
  - `remove_path` first confirms the branch can be removed.
  - Ensures the destination is single-predecessor, splitting if necessary.
  - Unloops any loops whose latch is dominated by the removed edge destination.
  - Finds all dominated BBs in the removable region, collects border BBs whose dominators may change, removes the branch and dead blocks, recomputes affected dominators, then repairs BB and loop placement in the loop tree.
- Placement repair is split across scopes:
  - `fix_bb_placement` moves one BB upward to the innermost loop compatible with its successors.
  - `fix_bb_placements` propagates those repairs backward through predecessors.
  - `fix_loop_placement`/`fix_loop_placements` reparent loops based on where their exit edges lead and mark LC-SSA or irreducible-region information as invalid when needed.
- `add_loop` creates a newly formed loop object, inserts it into the tree, walks its body, moves BBs/subloops from the outer loop, and rescans exits.
- Profile updating has two layers:
  - `scale_loop_frequencies` applies a simple multiplicative scale to all BBs in a loop.
  - `update_loop_exit_probability_scale_dom_bbs` and `scale_loop_profile` try to preserve realistic exit behavior and dominated-block counts when transforms change expected iteration counts.
- CFG synthesis helpers build canonical structures:
  - `create_empty_if_region_on_edge` splits an edge into condition/true/false/join blocks and installs a GIMPLE conditional.
  - `create_empty_loop_on_edge` creates header/latch blocks, wires the backedge, inserts IV setup and loop exit test, creates a loop object, and updates dominators/profile.
- Duplication is the most complex flow:
  - `duplicate_loop_body_to_header_edge` checks duplicability, computes profile scaling rules, duplicates subloop metadata and BBs in dominance order, redirects copied latch/special edges, optionally records cold exits to remove, preserves irreducible flags, updates dominators, and rescales both original and copied bodies.
  - `loop_version` uses the duplication hook once, rebuilds the copied region into a distinct loop, inserts a guarding condition on the entry edge, scales both loop versions, optionally reorders the copy in the instruction stream, and re-establishes preheaders.
- Shape normalization APIs `create_preheader` and `force_single_succ_latches` enforce invariants expected by many loop optimizers.

## Dependencies
- Depends directly on [`sources/gcc/gcc/cfgloop.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfgloop.h) and [`sources/gcc/gcc/cfghooks.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfghooks.h).
- Uses GIMPLE-specific helpers (`gimple-iterator.h`, `gimplify-me.h`, `tree-ssa-loop-manip.h`, `tree-cfg.h`) for synthetic condition/IV generation and loop versioning.
- Uses profile and dominance services from `sreal.h` and `cfganal.h`.
- Uses hierarchical discriminator support to tag duplicated iterations with distinct source-location discriminators.

## Integration Points
- Builds directly on the loop ownership/exit bookkeeping in [`sources/gcc/gcc/cfgloop.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfgloop.cc).
- Relies on generic CFG wrappers from [`sources/gcc/gcc/cfghooks.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfghooks.cc) for edge redirection, splitting, duplication, forwarder creation, and hook-mediated versioning support.
- Consumes analysis helpers from [`sources/gcc/gcc/cfgloopanal.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cfgloopanal.cc), especially for exit selection and structural predicates.
- Exposes the transformation substrate used by loop unrolling, peeling, vectorization, and loop versioning passes.

## Risks
- This file performs incremental repairs of dominators, loop trees, exit caches, and profile counts simultaneously. Incomplete repair in any one dimension can leave the compiler in a subtly inconsistent state.
- Several transforms assume normalized loop shapes or dominance properties that are only partially asserted in the code.
- Profile scaling is heuristic and tries to preserve realism, but inconsistent original profiles can make exact repair impossible; the code sometimes degrades probability quality instead.
- The implementation mixes generic CFG concepts with GIMPLE-only code paths (synthetic condition/IV insertion, versioning PHI adjustment), so callers must respect IR-specific applicability.
- Duplication and versioning copy both structure and metadata. If a new loop field is added and not mirrored in `copy_loop_info`, transformations can silently lose semantic constraints or optimization hints.

## Test/Build Signals
- Structural correctness is indirectly validated by subsequent `verify_flow_info` and `verify_loop_structure` checks after transforms.
- Dump-file messages document decisions such as preheader creation, exit-probability updates, latch merging, and loop scaling.
- Successful downstream passes that require `LOOPS_HAVE_PREHEADERS` or `LOOPS_HAVE_SIMPLE_LATCHES` are an important behavioral signal that normalization APIs worked.
- Loop-versioning and duplication paths are especially sensitive; failures there typically surface as dominator, SSA, or loop-structure verification issues in checking builds.
