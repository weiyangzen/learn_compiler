# Research: sources/gcc/gcc/lra-coalesce.cc

## Purpose

`lra-coalesce.cc` implements a focused LRA pass that coalesces spilled pseudos to eliminate move instructions, especially memory-to-memory moves introduced by prior spilling. The pass deliberately restricts itself to spilled pseudos and avoids special reload pseudos, because broader coalescing could increase conflicts, trigger extra spills, and create LRA cycling.

The pass performs simple RTL transformations rather than full reallocation. Its goal is to merge compatible pseudo groups, rewrite affected instructions to refer to a chosen representative pseudo, delete resulting no-op moves, and update live information so the next constraint pass sees a cleaner RTL stream.

## Important APIs and Data Structures

Coalesced-group representation
- `first_coalesced_pseudo` and `next_coalesced_pseudo` implement a cyclic-list union structure for pseudo groups.
- `first_coalesced_pseudo[regno]` is the chosen representative for a pseudo's coalesced group.
- `next_coalesced_pseudo` links members in a cycle, allowing group merges without a separate container type.

Key helpers
- `move_freq_compare_func` sorts candidate move insns by basic-block execution frequency, then by insn UID for determinism.
- `merge_pseudos` merges one coalesced group into another, updates the representative's live ranges with `lra_merge_live_ranges`, tracks disappearing pseudos in `coalesced_pseudos_bitmap`, and updates biggest mode with `lra_update_biggest_mode`.
- `substitute` recursively walks RTL and replaces any coalesced pseudo with its representative.
- `substitute_within_insn` applies that substitution to one insn body.
- `update_live_info` rewrites BB live-in/live-out bitmaps so removed pseudos are replaced with their representatives.
- `coalescable_pseudo_p` excludes pseudos with equivalence metadata, avoiding stale `ira_reg_equiv` state.

Global pass state
- `lra_coalesce_iter`: pass iteration counter used for dumps.
- `coalesced_pseudos_bitmap`: pseudos that disappear after group merging.
- `used_pseudos_bitmap`: representative pseudos that need to be added back into rewritten live bitmaps.

## Control Flow

The pass entry point is `lra_coalesce()`.
1. It starts `TV_LRA_COALESCE`, emits a dump header, and initializes the per-pseudo group arrays so every pseudo begins as a singleton group.
2. It allocates a temporary `sorted_moves` array indexed by insn UID capacity and scans all basic blocks for candidate move insns.
3. A move is considered only if:
   - the insn has a `single_set`,
   - source and destination are both pseudos,
   - both pseudos are still spilled (`mem_move_p` means `reg_renumber < 0` for both),
   - neither pseudo has equivalence information that would need synchronized updates,
   - the set has no side effects,
   - and the source/destination live ranges do not intersect.
4. It sorts those candidate moves by frequency so frequently-executed moves are coalesced first.

Coalescing phase
1. For each sorted move:
   - If both pseudos are already in the same coalesced group, the move is already redundant and is counted as coalesced.
   - Otherwise, if the representatives' current live ranges still do not intersect, it records all insns involving either pseudo in `involved_insns_bitmap` and merges the groups with `merge_pseudos`.
2. `merge_pseudos` updates every member's representative, splices the cyclic lists, merges live ranges, and widens biggest mode on the representative if needed.

Rewrite and cleanup phase
1. The pass walks all basic blocks again.
2. For each BB, it rewrites `df_get_live_in(bb)` and `df_get_live_out(bb)` through `update_live_info` so coalesced pseudos are replaced with surviving representatives.
3. For any insn whose UID appears in `involved_insns_bitmap`, it recursively substitutes coalesced pseudos in the insn pattern.
4. If substitution changed the insn, it refreshes regno metadata with `lra_update_insn_regno_info`.
5. If the insn becomes a no-op move (`single_set` plus `set_noop_p`), it marks the move deleted with `lra_set_insn_deleted`.

Post-processing phase
1. For each representative that absorbed other pseudos, the pass calls `lra_set_regno_unique_value`.
2. This explicitly breaks any accidental value identity that could become invalid after coalescing, particularly across inheritance-related scenarios described in the file comment.
3. It logs the coalesced-move count, frees temporary arrays/bitmaps, stops the timevar, and returns whether any moves were coalesced.

## Dependencies

The file depends on GCC RTL/LRA infrastructure rather than frontend or high-level middle-end code:
- Headers: `rtl.h`, `df.h`, `ira.h`, `recog.h`, `regs.h`, `predict.h`, `lra-int.h`, plus basic GCC support headers.
- Global state: `reg_renumber`, `lra_reg_info`, `ira_reg_equiv`, `regno_reg_rtx`, `cfun`, and `lra_dump_file`.
- Utility functions: `single_set`, `side_effects_p`, `set_noop_p`, `lra_merge_live_ranges`, `lra_copy_live_range_list`, `lra_update_biggest_mode`, `lra_intersected_live_ranges_p`, `lra_update_insn_regno_info`, `lra_set_insn_deleted`, and `lra_set_regno_unique_value`.
- CFG/dataflow APIs: `FOR_EACH_BB_FN`, `FOR_BB_INSNS_SAFE`, `df_get_live_in`, `df_get_live_out`, `BLOCK_FOR_INSN`, and `REG_FREQ_FROM_BB`.

Its dependency profile shows it is a local cleanup pass embedded inside the LRA loop, not a general-purpose global coalescer.

## Integration Points

`lra-coalesce.cc` fits between spill-heavy LRA stages and the next constraint pass.
- It consumes the fact that certain pseudos remain spilled (`reg_renumber < 0`), which is typically a consequence of assignment/spill decisions made by `lra-assigns.cc`.
- It rewrites RTL in place and updates dataflow bitmaps so later LRA stages see merged pseudos consistently.
- Deleted no-op moves reduce follow-up constraint noise and help avoid generating extra reload instructions for memory-memory transfers.

The pass also coordinates with value-tracking semantics.
- By forcing a unique value on representatives of merged groups, it protects later allocation/value-equality logic from making unsound aliasing assumptions after coalescing.

## Risks

The pass is intentionally conservative, and the main risks are around violating assumptions that keep it safe:
- Live-range mistakes would be serious: if intersecting pseudos were merged, the representative could become simultaneously live in incompatible positions.
- Equivalence handling is incomplete by design: pseudos with `ira_reg_equiv` state are skipped because coalescing them without updating equivalence metadata would be incorrect.
- RTL substitution is recursive and broad; missing a nested `REG` occurrence or rewriting an insn without refreshing regno metadata would desynchronize LRA bookkeeping.
- The cyclic-list group structure is compact but easy to misuse; a bad merge could corrupt representative tracking for later substitutions.
- The inheritance-related warning near the end shows that value identity after coalescing is subtle. Without `lra_set_regno_unique_value`, later allocation could incorrectly reuse a hard register across semantically different values.

## Test and Build Signals

The file includes several built-in observability points:
- Timevar `TV_LRA_COALESCE`.
- Dump output keyed by `lra_coalesce_iter`, including per-move coalescing decisions, move removals, and final coalesced-move totals.
- `lra_assert` checks around expected move shape and representative logic.

Practical test/build signals are indirect:
- Successful coalescing should reduce move count in LRA dumps and remove memory-memory moves before the next constraint pass.
- Failures would surface as incorrect live-bitmaps, stale regno info, or later LRA miscompilations/assertions.
- Because the pass is frequency-aware, target regression tests with hot copy chains or spill-heavy code are the best natural stressors, even though this file itself contains no standalone tests.
