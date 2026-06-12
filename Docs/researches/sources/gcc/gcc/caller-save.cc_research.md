# Research: sources/gcc/gcc/caller-save.cc

## Purpose

`caller-save.cc` implements GCC's caller-save pass in the RTL backend. It identifies call-clobbered hard registers that remain live across calls, allocates stack slots for saving them, and inserts save/restore instructions around calls and block boundaries so reload and later backend stages can preserve values that the callee ABI would otherwise destroy.

## Important APIs and Data Structures

Global state in this file tracks both target capabilities and per-function save activity:

- `regno_save_mode[hardreg][words]`: target-chosen mode usable to save a hard register or register group.
- `cached_reg_save_code` / `cached_reg_restore_code`: memoized recognizer results for candidate save/restore patterns.
- `regno_save_mem[hardreg][words]`: stack locations reserved for saving individual or grouped hard registers.
- `save_slots[]`, `save_slots_num`: reusable stack slots across reload iterations.
- `hard_regs_saved`, `n_regs_saved`: current scan-time set of registers already spilled to save slots.
- `referenced_regs`: temporary set filled while scanning an insn for register uses.

Key routines:

- `init_caller_save()`: probes the target to determine which hard registers are savable and whether simple save/restore insns exist for them.
- `init_save_areas()` and `setup_save_areas()`: clear and allocate per-function spill slots, optionally with slot sharing.
- `save_call_clobbered_regs()`: main transformation pass over `reload_insn_chain`.
- `reg_save_code()` / `reg_restore_code()`: recognize and cache legal save/restore instruction codes for a `(reg, mode)` pair.
- `insert_save()`, `insert_restore()`, `insert_one_insn()`: construct and splice caller-save RTL around an existing chain node.
- `mark_set_regs()`, `add_stored_regs()`, `mark_referenced_regs()`, `mark_reg_as_referenced()`, `replace_reg_with_saved_mem()`: helpers for liveness/reference analysis and debug-insn rewriting.

For slot sharing under IRA, the file defines `struct saved_hard_reg`, which records a hard register, the aggregate call frequency requiring saves, the chosen stack slot, and linkage for chains of registers sharing the same slot.

## Control Flow

The implementation runs in three major phases.

`init_caller_save()` performs target capability discovery:

1. For every hard register and plausible multiword width, call `HARD_REGNO_CALLER_SAVE_MODE` to find a candidate save mode.
2. Clear `savable_regs` entries that have no valid single-word save mode.
3. Choose a representative base-register-plus-offset memory address that is valid for all save modes, falling back to register-indirect if necessary.
4. Build prototype RTL patterns `mem = reg` and `reg = mem`.
5. Use `recog_memoized`, `extract_insn`, and `constrain_operands` via `reg_save_code` to prove the target can emit simple save/restore instructions; otherwise mark that register unsavable.

`setup_save_areas()` allocates stack storage:

1. Walk `reload_insn_chain` and inspect each non-noreturn call.
2. Compute hard registers live throughout the call, intersect them with ABI clobbers and `savable_regs`, and accumulate call frequency per hard register.
3. If IRA slot sharing is enabled, build a conflict matrix between saved hard registers based on calls that require them simultaneously.
4. Sort saved registers by frequency, then either reuse previous iteration slots, share a compatible slot with a non-conflicting saved register, or allocate a fresh stack slot.
5. Without slot sharing, allocate save space greedily for widest contiguous register groups first and derive per-word addresses with `adjust_address_nv`.
6. Assign the frame alias set to all save memories.

`save_call_clobbered_regs()` rewrites the RTL chain:

1. Scan each insn in `reload_insn_chain` while tracking `hard_regs_saved`.
2. Before ordinary insns, if any currently saved hard register is referenced, restore it first. Jumps conservatively force restore of all saved registers.
3. After each restore decision, remove from `hard_regs_saved` any registers overwritten by the current insn.
4. On eligible call insns, recompute hard registers live through the call, widen save modes for pseudos spanning multiple hard registers, subtract fixed regs, regs already saved, and regs set by the call, then intersect with callee ABI clobbers.
5. Insert save insns before the call for each required register or register group and update the saved-set state.
6. If the call has a `REG_RETURNED` note describing a cheap return-value location that is itself clobbered, insert an extra move to preserve that value.
7. For debug insns, replace references to still-saved hard registers with their save-slot memories instead of forcing restores, preserving debug consistency.
8. At each basic-block boundary, restore any remaining saved registers, placing restores before jumps or after other final insns as appropriate. Special handling moves notes around trailing debug insns to avoid `-g` vs `-g0` divergence.

## Dependencies

This file is deeply tied to GCC backend RTL and reload infrastructure:

- RTL/model headers: `rtl.h`, `emit-rtl.h`, `recog.h`, `rtl-iter.h`
- Reload/dataflow/register allocation support: `reload.h`, `df.h`, `regs.h`
- Target and ABI interfaces: `target.h`, `function-abi.h`, `insn-config.h`
- Memory/addressing and aliasing: `addresses.h`, `alias.h`
- Backend/shared compiler state: `backend.h`, `tm_p.h`, `dumpfile.h`, `tree.h`, `predict.h`

It relies on target hooks and macros such as `targetm.hard_regno_mode_ok`, `HARD_REGNO_CALLER_SAVE_MODE`, `FIRST_PSEUDO_REGISTER`, `MOVE_MAX`, `UNITS_PER_WORD`, and callee-ABI queries from `insn_callee_abi(insn)`.

## Integration Points

- Runs against `reload_insn_chain`, so it integrates directly with reload/post-allocation RTL processing rather than earlier GIMPLE or IRA passes.
- Consumes liveness data from chain nodes (`live_throughout`) and register renumbering from global allocator state (`reg_renumber`).
- Uses target recognizer output to ensure inserted save/restore patterns are valid machine instructions for the current backend.
- Cooperates with IRA through `flag_ira_share_save_slots`, conflict analysis, and slot reuse across reload iterations.
- Updates basic-block heads/ends and chain links when inserting insns, so later RTL passes see a consistent CFG/insn-chain view.
- Includes generated GC support via `gt-caller-save.h` for GTY-managed globals like the cached prototype RTL objects.

## Risks

- Correctness depends on subtle interaction between liveness, partial subregs, ABI clobbers, and multiword hard-register groupings; mistakes here can silently corrupt values across calls.
- `mark_referenced_regs` is intentionally conservative for partial subreg writes and jumps; this can increase restore traffic, but relaxing it incorrectly would be dangerous.
- Slot-sharing logic under IRA uses an explicit conflict matrix and frequency-based coloring heuristic; bugs there could alias incompatible saves into one stack slot.
- The file assumes simple `SET`-based save/restore patterns discovered during initialization remain sufficient after actual stack addresses are substituted, leaving harder target-specific sequences unsupported.
- Debug-insn rewriting tries to avoid semantic changes in non-debug code paths, but mismatches between saved register state and memory substitution could affect debug quality.
- Several assertions guard common corruption modes, such as missing `regno_save_mem` for a register being saved/restored; failures there indicate earlier pipeline inconsistency rather than graceful recovery.

## Test/Build Signals

- Successful target probing in `init_caller_save()` is a build/runtime signal: unsavable registers are removed up front when recognition or constraints fail.
- Dump output under `dump_file` can show whether registers reused old slots, shared slots, or allocated new ones, which is useful for backend diagnostics.
- Correct operation depends on valid `reload_insn_chain` liveness and register renumbering data; backend regression tests that stress calls with live pseudos and hard-register assignments are relevant.
- Multiword save/restore behavior, sibling calls, `REG_RETURNED`, and noreturn calls all have dedicated branches and should be covered by RTL regression tests.
- Debug-info stability is an explicit concern because the pass rewrites `DEBUG_INSN_P` operands and moves notes around trailing debug insns; compare-debug style testing is a strong signal for regressions.
