# Research: sources/gcc/gcc/pair-fusion.cc

## Purpose

`pair-fusion.cc` implements the RTL-level optimization pass that tries to replace two adjacent scalar loads or stores with a target-specific paired memory instruction such as load-pair or store-pair. The pass is built on RTL SSA, operates per basic block, and is responsible for both discovering candidate accesses and rewriting the instruction stream when a safe and profitable fusion opportunity exists. It also has a secondary role after register allocation: promote existing non-writeback pairs into writeback forms when a trailing base update can be folded into the pair.

## Important APIs and Data Structures

- `pair_fusion::run()` initializes block-by-block processing over `crtl->ssa->bbs()`.
- `pair_fusion::process_block(bb_info *bb)` scans a basic block, tracks load/store candidates, optionally promotes existing pairs to writeback, and then performs pair formation and tombstone cleanup.
- `pair_fusion_bb_info` is the per-basic-block working set. It owns:
  - `expr_map`: groups accesses by `MEM_EXPR` base plus encoded load/fp/size key.
  - `def_map`: groups accesses by RTL SSA base definition plus encoded key.
  - `canon_base_map`: canonicalizes autoincrement-derived base defs back to an original base plus offset.
  - tombstone tracking state for temporarily dead stores.
- `lfs_fields` and `encode_lfs`/`decode_lfs` pack `{load_p, fpsimd_p, size}` into a compact hash key so only structurally compatible accesses are grouped.
- `access_group` and `access_record` maintain accesses ordered by byte offset. The splay tree provides efficient lookup by offset while the list preserves adjacent-offset iteration.
- `base_cand` models a viable base register choice for a candidate pair, including whether a base must be rewritten from one insn to the other and the dataflow hazards constraining movement.
- `alias_walker`, `store_walker`, and `load_walker` encapsulate the bounded alias-analysis walk between the two candidate instructions.
- `store_change_builder` sequences store-pair rewrites in RTL SSA order, handling the cases where a store can be repurposed in place versus when a new pair insn must be inserted.
- RTL SSA utilities are heavily relied on: `insn_change`, `change_insns`, `create_insn`, `create_set`, `create_use`, `reparent_use`, `restrict_movement`, and `recog`.

## Control Flow

The pass constructor computes dominators, runs `df_analyze`, and builds `crtl->ssa`; the destructor flushes pending SSA updates, optionally cleans the CFG, frees dominators, and destroys RTL SSA state. `run()` immediately exits if neither loads nor stores are being tracked by the target hooks, otherwise it visits every RTL SSA basic block.

Within `process_block`, the pass iterates all nondebug instructions. For each real `SET`, it classifies memory operands as candidate loads or stores and feeds them to `track_access`. If post-RA and writeback handling is enabled, it also recognizes already-paired instructions via `pair_mem_insn_p` and tries `try_promote_writeback`.

`track_access` performs most front-end filtering: it rejects volatile memory, unsupported writeback forms, unsupported operand modes, unsuitable register operands, and non-register bases. It first prefers `MEM_EXPR` grouping when a decl-based base and known aligned offset exist. Otherwise it strips address offsets from RTL, resolves the base register’s RTL SSA definition, canonicalizes autoincrement-derived defs through `canon_base_map`, and records the access in `def_map`.

After scanning the block, `transform()` traverses both access maps. `transform_for_base` walks adjacent offsets within each group and calls `merge_pairs` whenever it finds two offset buckets separated by exactly one access size. `merge_pairs` merges the two candidate instruction lists in program order and repeatedly tries to fuse crossings while skipping over impossible same-side runs.

`try_fuse_pair` is the main legality filter. It normalizes program order, rejects overlapping load destinations and certain EH-sensitive combinations, computes viable bases with `get_viable_bases`, rejects non-address true dependencies, derives movement hazards via `first_hazard_after` and `latest_hazard_before`, performs bounded alias analysis through `do_alias_analysis`, chooses the best remaining base candidate, and computes the final legal insertion range. Loads are biased downward in the block; stores are biased upward to reduce pressure/live range growth.

`fuse_pair` performs the rewrite. It may rewrite one access to share the other’s base, normalize away autoincrement side effects with `extract_writebacks`, drop dead note-only uses, merge defs/uses from both source instructions, optionally fold in a trailing base update via `find_trailing_add`, and ask the target hook `pair_mem_ok_with_policy` whether the chosen memory form is acceptable. It then builds a target-specific pair RTL pattern with `gen_pair`, either repurposes an existing instruction or inserts a new one, records tombstones for temporarily dead stores, verifies movement legality and recognizability, repairs debug uses, commits the change group, and updates RTL SSA.

Store tombstones are removed only after pair formation completes for the block. `cleanup_tombstones` walks the block, reparents any surviving memory uses to the previous memory def, and deletes the tombstone insns.

## Dependencies

- RTL and target machinery: `rtl.h`, `backend.h`, `rtl-iter.h`, `df.h`, `cfgcleanup.h`, `tree-pass.h`.
- RTL SSA infrastructure: `rtl-ssa.h` provides the dominant analysis and rewrite framework this pass depends on.
- Tree and alias helpers: `tree-dfa.h`, `fold-const.h`, `tree-hash-traits.h`, `ordered-hash-map.h`, `print-tree.h`.
- Global compiler state: `cfun`, `crtl`, `reload_completed`, `dump_file`, dominance APIs, note handling, and instruction recognition.
- Target specialization comes through the virtual hooks declared in `pair-fusion.h`, especially pair legality, register suitability, writeback policy, and RTL pattern generation.

## Integration Points

- This file is the implementation half of the target-customizable `pair_fusion` abstraction declared in `pair-fusion.h`.
- It integrates into GCC’s RTL pass pipeline through target-specific pass wrappers elsewhere, not by registering itself here directly.
- The rewrite protocol is tightly coupled to RTL SSA; callers must have a valid `crtl->ssa` context and accept CFG cleanup triggered by pending updates.
- Debug info preservation is a first-class integration concern: `fixup_debug_use`, `fixup_debug_uses`, and `fixup_debug_uses_trailing_add` attempt to keep debug uses coherent after motion and writeback folding.
- Existing pair instructions feed back into the pass in post-RA mode through `try_promote_writeback`, so the pass is not only a pair creator but also a pair upgrader.

## Risks

- Alias handling is intentionally budgeted by `pair_mem_alias_check_limit()`. Once the budget is exhausted the pass conservatively assumes aliasing, which protects correctness but can make profitability highly target-tuning-sensitive.
- Address-register conflicts are conservatively treated as alias hazards when two candidate-related memory expressions reference the same register but different reaching defs; the comment cites PR116783, indicating known fragility around alias precision.
- The pass relies on detailed RTL SSA invariants and temporarily inconsistent debug-use states during change construction. A bug in reparenting, note filtering, or movement restriction could create hard-to-debug IR corruption.
- Frame-related and EH-sensitive instructions are often rejected conservatively. This limits opportunities but avoids subtle unwind/debug regressions.
- Pre-RA handling of frame/arg pointer based addressing is intentionally disabled in many cases because elimination and address reloading can otherwise produce worse code or invalid pair offsets.
- Store tombstones defer deletion until later in the block. Any future change that assumes immediate deletion of dead stores would need to account for this delayed cleanup model.

## Test/Build Signals

- The file contains extensive `dump_file` tracing for tracking decisions, hazard selection, alias-budget exhaustion, trailing add folding, and debug-use repair, indicating that dump-based regression inspection is an expected validation path.
- It uses many `gcc_assert`, `gcc_checking_assert`, and `gcc_unreachable` checks around SSA invariants, movement legality, note structure, and base canonicalization, so checking builds should catch many contract violations early.
- `rtl_ssa::recog` and `verify_insn_changes` are explicit validation gates before committing rewrites, making successful recognition and SSA verification the primary local correctness signals.
- Because correctness depends on target hooks, meaningful testing must include target-specific codegen regressions for pair formation, writeback promotion, debug info, EH/frame-related cases, and both pre- and post-register-allocation pipelines.
