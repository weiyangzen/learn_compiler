# Research: sources/gcc/gcc/late-combine.cc

## Purpose
`late-combine.cc` implements the RTL pass `late_combine`, a late-stage instruction-combination pass that runs on GCC's RTL SSA form. Its two explicit goals are removing single-set definitions by substituting them into all uses, and fusing condition-code setters with a related producer into a `PARALLEL` instruction. The pass is designed to work both before and after register allocation, but it is more conservative before reload to avoid increasing register pressure or moving instructions aggressively.

## Important APIs and Data Structures
- `pass_data_late_combine` and `pass_late_combine`: register the pass with GCC's RTL pass pipeline and gate execution on `optimize > 0` and `flag_late_combine_instructions`.
- `late_combine`: per-function driver with methods `execute`, `optimizable_set`, `check_register_pressure`, `check_uses`, `combine_into_uses`, `parallelize_insns`, `combine_cc_setter`, and `combine_insn`.
- `insn_combination`: encapsulates one substitution attempt for a single definition. It owns the RTL/SSA rollback state (`insn_change_watermark`, `obstack_watermark`), the defining instruction/set, and the resulting `auto_vec<insn_change *>`.
- Core RTL SSA types: `set_info`, `use_info`, `insn_info`, `use_array`, `def_array`, and `insn_change`.
- Helper services from RTL SSA and recognizer code: `remove_uses_of_def`, `merge_access_arrays`, `restrict_movement`, `recog`, `changes_are_worthwhile`, `verify_insn_changes`, `single_set_info`, `can_move_insn_p`, `constrain_operands`, and `preprocess_constraints`.
- `m_worklist`: collects instructions moved earlier than the current cursor so they can be revisited without restarting the full pass.

## Control Flow
`late_combine::execute` initializes dominators, DF info, and `rtl_ssa::function_info`, then walks non-debug instructions in order. For each instruction it tries `combine_insn`, which first asks whether the instruction is a removable single-set definition (`optimizable_set`) and then attempts either substitution into all uses (`combine_into_uses`) or CC fusion (`combine_cc_setter`).

The substitution path is driven by `insn_combination::run`. It starts with a tentative delete of the defining instruction, recursively visits all direct nondebug uses and degenerate PHI uses, and for each use tries to rewrite the RTL pattern, recompute use-def information, restrict legal movement, and re-recognize the instruction. If all candidate changes are valid, profitable, and pass SSA verification, it applies optional updates for debug instructions and notes, confirms the change group, and commits via `crtl->ssa->change_insns`.

The CC-fusion path is narrower. `combine_cc_setter` scans uses of a CC-register setter for another single-set definition in the same EBB. `parallelize_insns` substitutes the non-CC producer into the CC setter, builds merged use/def arrays, checks movement legality, constructs or reuses a `PARALLEL`, runs recognition and verification, removes stale `REG_EQUAL`/`REG_EQUIV` notes, and commits the replacement while deleting the original producer.

## Dependencies
- GCC RTL infrastructure: `rtl.h`, `print-rtl.h`, recognizer helpers, target hooks, and CFG cleanup.
- Dataflow and RTL SSA: `df.h`, `rtl-ssa.h`.
- Pass manager and target state: `tree-pass.h`, `target.h`, `dbgcnt.h`.
- Dominator and CFG services: `calculate_dominance_info`, `cleanup_cfg`, `free_dominance_info`.

## Integration Points
- The pass is created by `make_pass_late_combine` and integrates with GCC's RTL optimization pipeline.
- It updates `crtl->ssa`, relies on deferred SSA updates, and may trigger `cleanup_cfg` if pending updates alter control flow.
- It consults target hooks such as `targetm.cannot_copy_insn_p` and register-class information, so behavior is target-specific.
- It deliberately cooperates with debug info machinery by trying to preserve debug uses and by rewriting/removing `REG_EQUAL` and `REG_EQUIV` notes when transformations proceed.

## Risks
- Correctness depends on subtle availability and movement checks; an unsound `new_uses` merge or `restrict_movement` decision would create invalid RTL or stale SSA relations.
- The before-reload heuristics are intentionally conservative. If they are too weak, the pass can increase hard-register pressure or cause spill failures; if too strong, it loses optimization opportunities.
- Debug and note preservation is best-effort. Some cases intentionally degrade to unknown debug locations or note deletion.
- The worklist revisit scheme assumes no backward dependency cycles among moved instructions; the code comments justify this, but the invariant is nontrivial.

## Test/Build Signals
- The pass emits detailed dump output when `dump_file` and `TDF_DETAILS` are enabled, which is the main built-in observability mechanism.
- `dbg_cnt (::late_combine)` provides bisection control for isolating miscompilations.
- The file depends on successful recognizer validation (`recog`) and SSA verification (`verify_insn_changes`); build or runtime assertion failures here are strong signals of integration breakage.
- Because the pass is target-sensitive and reload-phase-sensitive, regression coverage needs both pre-RA and post-RA cases, especially around CC fusion, debug uses, note-only uses, and allocatable hard-register interactions.
