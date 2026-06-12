# Research: sources/gcc/gcc/lra-assigns.cc

## Purpose

`lra-assigns.cc` implements the main LRA assignment pass that gives hard registers to newly-created reload pseudos and, when possible, to additional pseudos that remain unassigned. Its core job is to make every reload pseudo allocatable for the next constraint pass, preferring direct assignment first and falling back to spilling already-assigned pseudos when necessary. The pass does not rewrite RTL itself; instead, it updates allocation state, marks changed pseudos/insns, and relies on later LRA phases to revisit affected instructions.

A secondary purpose is code quality improvement. The pass forms copy-connected "threads" of reload and inheritance pseudos, propagates hard-register preferences through those copy edges, and tries to align connected pseudos on the same hard register so later move cleanup is easier. It also revisits non-reload pseudos after reload assignment, attempting to reuse newly-freed hard registers.

## Important APIs and Data Structures

`regno_assign_info`
- Per-pseudo thread metadata: `first`, `next`, and thread `freq`.
- Used to group copy-connected reload/inheritance pseudos so sorting and preference decisions can treat them as related.

Live-range and liveness helpers
- `start_point_ranges`: maps each LRA program point to live ranges starting there.
- `live_hard_reg_pseudos`: per-program-point bitmap of pseudos currently assigned to hard registers.
- `live_reload_and_inheritance_pseudos`: per-program-point bitmap of reload/inheritance pseudos still relevant for preference/conflict handling.
- `live_pseudos_reg_renumber`: snapshot of assignment state aligned with `live_hard_reg_pseudos`, so temporary spill/assign simulations do not need to trust global `reg_renumber`.
- Sparsesets `live_range_hard_reg_pseudos`, `live_range_reload_inheritance_pseudos`, and `conflict_reload_and_inheritance_pseudos` are reused as scratch structures while scanning overlaps.

Sorting and preference state
- `regno_allocno_class_array`: cached result of `lra_get_allocno_class`.
- `regno_live_length`: cached total live-range length per pseudo.
- `reload_pseudo_compare_func` orders reload/inheritance pseudos by class size, register width, thread frequency, thread grouping, and live length.
- `pseudo_compare_func` orders non-reload pseudos mostly by static-chain priority and frequency.

Assignment and spill helpers
- `find_hard_regno_for_1` is the core allocator. It evaluates candidate hard registers against conflict sets, multi-register constraints, target restrictions, saved-register cost, propagated preferences, target hook priority, and optional usage leveling.
- `find_hard_regno_for` wraps the core allocator and tries a pseudo's preferred class before the allocno class when that differs.
- `spill_for` evaluates candidate hard registers by simulating spills of overlapping assigned pseudos, then choosing the cheapest viable combination.
- `assign_hard_regno`, `assign_temporarily`, `update_lives`, and `lra_setup_reg_renumber` keep live-state bitmaps, usage counters, and propagated preferences synchronized.

Externally-visible entry points
- `lra_assign(bool &fails_p)`: main pass entry.
- `lra_setup_reg_renumber(int regno, int hard_regno, bool print_p)`: shared state-update routine used by this pass and related LRA logic.
- `lra_split_hard_reg_for(bool fail_p)`: fallback path that tries to split a hard-register live range when reload assignment still failed.

Target/compiler integration hooks and globals
- Uses target hooks such as `targetm.register_priority`, `targetm.register_usage_leveling_p`, `targetm.hard_regno_mode_ok`, and `targetm.spill_class`.
- Depends heavily on global LRA/IRA state such as `lra_reg_info`, `reg_renumber`, `ira_class_hard_regs`, `ira_reg_equiv`, `lra_inheritance_pseudos`, `lra_split_regs`, and `lra_constraint_new_regno_start`.

## Control Flow

`lra_assign` is the primary orchestrator.
1. It starts timing/logging, allocates working arrays, caches allocno classes and live-range lengths, and forms thread metadata with `init_regno_assign_info`.
2. It builds `start_point_ranges`, initializes liveness bookkeeping with `init_lives`, and replays current assignments into the live bitmaps using `setup_live_pseudos_and_spill_after_risky_transforms`.
3. That setup stage has two modes:
   - Normal mode simply records already-assigned pseudos into the live maps.
   - Correctness-repair mode rechecks existing allocations after risky transforms and forcibly spills pseudos whose new conflicts make the old assignment invalid.
4. It initializes reload/inheritance live data with `init_live_reload_and_inheritance_pseudos`, then delegates to `assign_by_spills`.

`assign_by_spills` drives actual assignment.
1. It collects all unassigned pseudos from `lra_constraint_new_regno_start` upward that still have references and a non-empty allocno class.
2. It runs up to two assignment iterations for reload-style pseudos:
   - Sort pseudos with `reload_pseudo_compare_func`.
   - For each pseudo, try `find_hard_regno_for`.
   - If no hard register is available and the pseudo is a true reload pseudo, call `spill_for`.
   - If assignment still fails, queue the reload pseudo for a second, more radical iteration.
3. The second iteration handles rare fragmentation cases by finding all assigned conflicting pseudos with `find_all_spills_for`, spilling them en masse, then retrying reload assignment.
4. After reload assignment, `improve_inheritance` walks inheritance pseudos and attempts to retarget connected pseudos onto the same hard register when that can be done safely.
5. If not in simple LRA mode, it separately tries to assign non-reload pseudos, with special care not to extend live ranges in ways that break inheritance/split undo logic. If direct assignment fails for some inheritance pseudos, it may retry using `targetm.spill_class`.

`find_hard_regno_for_1` computes a candidate assignment.
1. Build a hard-register conflict set from no-alloc regs, pseudo conflict masks, stack constraints, class restrictions, and value-based overlap rules.
2. Scan live hard-register pseudos and live reload/inheritance pseudos overlapping the target pseudo's live range.
3. Use copy-derived preferred hard-register profits to decrease cost for favorable candidates and increase cost when conflicting reloads prefer a candidate.
4. For each candidate hard register in the class:
   - Reject illegal mode/class placements, prohibited starts, multi-register misalignment, and overlap with the conflict set.
   - Add prologue/epilogue pressure cost for call-saved registers that would become live.
   - Pick the candidate with lowest cost, breaking ties using target register priority and optionally hard-register usage leveling.

`spill_for` evaluates spill scenarios.
1. For each candidate hard register in the pseudo's allocno class, compute which currently-assigned pseudos overlap the register at any point of the pseudo's live range.
2. Reject candidates that would require spilling protected pseudos, including special reload pseudos, PIC-related pseudos, and singleton-class reloads.
3. Temporarily remove spill candidates from liveness, assign the target pseudo, and see whether additional yet-unassigned reload/inheritance pseudos become assignable.
4. Score the scenario using spill frequency, number of "bad spill" pseudos, instruction-local conflicts, static-chain sensitivity, and equivalence-init savings.
5. Commit the best spill set by clearing their assignments and marking them in the accumulated spill bitmap.

After `assign_by_spills`, `lra_assign`:
1. Merges `all_spilled_pseudos` into `changed_pseudo_bitmap`.
2. Computes whether the pass avoided spilling ordinary pseudos.
3. Builds the set of insns that must be revisited on the next constraint pass and invalidates remembered alternatives for those insns.
4. Releases all temporary state, bumps iteration counters, enforces a checking-only maximum assignment-pass limit, resets `check_and_force_assignment_correctness_p`, and returns.

`lra_split_hard_reg_for` is the late fallback when assignment still failed.
1. It finds reload pseudos still unassigned.
2. For each such pseudo, it tries to identify the narrow insn range covering the reload with `find_reload_regno_insns`.
3. If possible, it calls `spill_hard_reg_in_range` to split an existing hard-register live range over that small interval.
4. If splitting fails and `fail_p` is true, it reports either asm-constraint-specific errors or a generic "unable to find a register to spill" fatal diagnostic.

## Dependencies

Direct header dependencies show this file sits at the center of GCC's RTL allocation machinery: `df.h`, `ira.h`, `recog.h`, `lra.h`, `lra-int.h`, `regs.h`, `target.h`, `backend.h`, and `function-abi.h`.

Runtime dependencies on other LRA/IRA facilities include:
- `lra_reg_info`: per-pseudo facts such as live ranges, frequencies, copies, conflict masks, restore info, and preferred hard-register profits.
- `lra_get_copy`, `lra_get_allocno_class`, `lra_setup_reload_pseudo_preferenced_hard_reg`, `lra_push_insn_by_uid`, `lra_set_used_insn_alternative_by_uid`, `lra_set_regno_unique_value`.
- Live-range utilities such as `lra_merge_live_ranges`, `lra_reg_val_equal_p`, and `lra_intersected_live_ranges_p`.
- IRA data tables such as `ira_class_hard_regs`, `ira_class_hard_regs_num`, `ira_reg_classes_intersect_p`, `ira_prohibited_class_mode_regs`, `ira_reg_equiv`, and `ira_reg_class_max_nregs`.
- Dataflow and CFG utilities: `df_set_regs_ever_live`, `df_regs_ever_live_p`, `ENTRY_BLOCK_PTR_FOR_FN`, `BLOCK_FOR_INSN`, and per-BB frequency queries.

The file also depends on target policy through hooks and target-specific hard-register rules. The allocator is therefore not only algorithmic but also target-parameterized.

## Integration Points

This pass is invoked after LRA constraint processing has created new reload, inheritance, split, optional reload, or subreg reload pseudos. Its outputs are consumed by:
- The next LRA constraint pass, through pushed insns and invalidated alternative caches.
- Later cleanup or transformation passes that rely on `reg_renumber`, updated hard-register usage, and refined pseudo preferences.
- `lra-coalesce.cc` and related move-cleanup logic indirectly, since assignment decisions influence which moves become trivially removable.

The file is tightly integrated with inheritance handling:
- It respects `restore_rtx` semantics so that undoing inheritance/split transforms does not silently extend live ranges in unsafe ways.
- It improves inheritance allocations after reload assignment by trying to align connected pseudos.

It also integrates with diagnostic/error handling:
- `lra_split_hard_reg_for` becomes the bridge from allocator failure to either another structural recovery attempt or a compiler-visible error.

## Risks

The pass is stateful and highly mutation-heavy. The main risks are:
- Liveness/map inconsistency: `reg_renumber`, `live_pseudos_reg_renumber`, `live_hard_reg_pseudos`, and start-point chains must stay coherent across temporary and committed spills. A missed update would corrupt future conflict checks.
- Multi-register and endianness corner cases: logic around `biggest_mode`, `hard_regno_nregs`, `nregs_diff`, and impossible start positions is subtle and architecture-sensitive.
- Cycling/quality regressions: the file explicitly avoids some attractive reallocations because they can trigger extra constraint passes or LRA infinite cycling.
- Target-hook dependence: a malformed target hook or class table can make assignment impossible or non-optimal, especially for constrained singleton classes.
- Correctness after risky transforms: the presence of `check_and_force_assignment_correctness_p` indicates upstream transforms can invalidate previous allocations; this file must detect and repair those cases conservatively.
- Error-path fragility: `lra_split_hard_reg_for` depends on recognizing the compact insn window for a reload pseudo. If that inference fails, recovery falls back to hard errors.

## Test and Build Signals

The file contains several built-in signals useful for debugging and validation:
- Timevars `TV_LRA_ASSIGN` and assignment iteration counters `lra_assignment_iter` / `lra_assignment_iter_after_spill`.
- Extensive `lra_dump_file` logging for assignment attempts, spills, inheritance improvements, and hard-reg splitting decisions.
- `lra_assert`, `gcc_assert`, and `gcc_unreachable` checks guarding structural assumptions.
- A checking-only hard limit `LRA_MAX_ASSIGNMENT_ITERATION_NUMBER` that turns persistent former-reload spilling into an internal error, explicitly intended to catch machine-description or allocator bugs during checked builds.
- `lra_dump_insns_if_possible` after successful hard-register splitting, which helps confirm recovery behavior.

From a build/test perspective, this file is exercised indirectly by GCC target test suites that stress reloads, constrained inline asm, inheritance, multi-register pseudos, and architectures with narrow register classes. The code itself does not define standalone tests, so regressions are primarily surfaced through RTL/LRA failures, dump-file analysis, or target-specific miscompilations.
