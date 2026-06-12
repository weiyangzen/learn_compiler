# Research: sources/gcc/gcc/lra.cc

## Purpose
`lra.cc` is the driver and shared utility layer for GCC's Local Register Allocator (LRA), the pass that replaces the legacy reload pass. It coordinates iterative constraint solving, pseudo creation, spilling, inheritance, rematerialization, and final hard-register substitution while keeping a custom per-insn and per-pseudo model synchronized with RTL.

## Important APIs/Data Structures
- `lra(FILE *, int)`: main pass entry point. It initializes LRA state, runs nested allocation/spill loops, finalizes RTL, and tears down temporary structures.
- `lra_create_new_reg_with_unique_value`, `lra_create_new_reg`, `lra_set_regno_unique_value`: create or retag pseudos and keep LRA's value-tracking metadata consistent.
- `lra_emit_add`, `lra_emit_move`, `lra_process_new_insns`: helper emitters that generate valid RTL fragments and immediately reconcile LRA metadata, stack offsets, and work queues.
- `lra_update_insn_regno_info`, `lra_invalidate_insn_regno_info`, `lra_get_insn_regs`: maintain per-insn register-use summaries used by later subpasses.
- `lra_push_insn`, `lra_push_insn_and_update_insn_regno_info`, `lra_pop_insn`: manage the worklist of instructions whose constraints must be revisited.
- Global state includes `lra_reg_info` (`class lra_reg *`), `copy_vec`, `lra_constraint_insn_stack`, `lra_constraint_insn_stack_bitmap`, and policy flags such as `lra_simple_p`, `lra_reg_spill_p`, `lra_hard_reg_split_p`, and `lra_asm_error_p`.
- Bitmaps such as `lra_inheritance_pseudos`, `lra_split_regs`, `lra_optional_reload_pseudos`, `lra_subreg_reload_pseudos`, and `lra_postponed_insns` capture pseudo classes and deferred work across iterations.

## Control Flow
The file starts by providing low-level helpers for pseudo creation and dead-insn cleanup, then exposes emitters that build new RTL while respecting target recognition rules. It builds and maintains two key metadata layers: insn-recognition data keyed by UID and common per-pseudo data keyed by regno. `lra_update_insn_regno_info` recursively scans RTL and records reads, writes, early clobbers, and call-usage memory references so later passes can make fast allocation decisions without repeatedly traversing raw RTL.

The main `lra` routine initializes dump state, creates a `Pmode` pseudo, removes scratch operands, disables expensive DF rescans, seeds the instruction stack with all insns, and initializes live-range, constraint, equivalence, and bitmap state. It then runs a nested loop: the inner loop repeatedly performs constraint transformations, elimination, optional inheritance, live-range construction, assignment, undo-inheritance/coalescing, and hard-register splitting on failure; the outer loop decides whether additional spilling/rematerialization passes are needed and restarts assignment after spill slot creation updates elimination offsets.

After convergence, `lra` restores scratches, performs final elimination and code-change hooks, regenerates note state, repairs abnormal edges/basic blocks if needed, unshares RTL, and optionally revalidates instruction recognition. The surrounding helpers make sure inserted or transformed insns immediately re-enter the worklist with updated stack-pointer offsets and operand metadata.

## Dependencies
- Core GCC RTL and CFG infrastructure: `rtl.h`, `recog.h`, `cfgrtl.h`, `cfgbuild.h`, `df.h`, `regs.h`.
- IRA/LRA internals: `ira.h`, `lra.h`, `lra-int.h`, plus many extern subpasses called from `lra()` such as `lra_constraints`, `lra_inheritance`, `lra_create_live_ranges`, `lra_assign`, `lra_spill`, `lra_remat`, and `lra_eliminate`.
- Target hooks and machine description helpers from `target.h`, `tm_p.h`, `optabs.h`, and generated `gen_*` recognizers.
- Diagnostic and dump support from `print-rtl.h` and the pass timing API via `timevar_push/pop(TV_LRA)`.

## Integration Points
- Upstream passes hand LRA an RTL function plus IRA-produced allocation preferences and no-alloc register sets; LRA consumes those through globals such as `ira_no_alloc_regs`.
- Downstream reload-complete consumers depend on `reload_completed = 1`, regenerated increment/dead notes, repaired CFG edges, and unshared RTL.
- Target back ends integrate through instruction recognizers (`recog_memoized`, `asm_noperands`), add patterns (`have_addptr3_insn`, `gen_add2_insn`), spill-class hooks (`targetm.spill_class`), and ABI save rules (`crtl->abi->clobbers_full_reg_p`).
- Internal LRA subpasses communicate almost entirely through the globals and helper APIs defined here: reg info arrays, copy lists, postponed-insn bitmaps, and the constraint work stack.

## Risks
- Metadata drift is the central failure mode: if emitted/deleted/substituted RTL does not trigger the matching invalidation/update path, later subpasses will reason from stale register-use or stack-offset data.
- The nested fixpoint logic is sensitive to target-specific recognition behavior. The file contains special fallbacks for add/move generation, scratch removal, and hard-register splitting because target patterns can reject apparently simple RTL.
- LRA explicitly stops relying on normal DF rescans for performance. That improves speed but raises the cost of any missed local bookkeeping bug.
- Several control paths manipulate EH notes, abnormal edges, split basic blocks, and postponed reload insns. Reordering mistakes here can become latent CFG or exception-handling bugs.

## Test/Build Signals
- `check_rtl(false/true)` is the built-in structural validation signal, gated by `flag_checking`.
- Dumps via `lra_dump_file` and `lra_verbose` expose bitmap contents, emitted insns, and phase restarts; they are the main debugging aid for allocation convergence issues.
- Successful completion sets `reload_completed`, updates notes via `update_inc_notes`, and may trigger `find_many_sub_basic_blocks` and `commit_edge_insertions`, which are indirect signals that CFG-sensitive transformations occurred.
- There are no local unit tests in the file; confidence comes from full compiler bootstrap/regression coverage and target-specific LRA torture cases.
