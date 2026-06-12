# Research: sources/gcc/gcc/df-scan.cc

## Purpose
`df-scan.cc` is the implementation of GCC's RTL scanning phase for dataflow (`DF_SCAN`). It walks basic blocks and RTL instructions, discovers register defs/uses and artificial entry/exit references, installs them into global DF tables, and keeps the scan incrementally maintainable and verifiable.

## Important APIs/data structures
- `df_collection_rec`: temporary per-scan accumulator of defs, uses, note-uses, and multiword hard-register records before canonicalization and installation.
- `df_scan_problem_data`: scan-private storage for object pools and bitmap obstacks used to allocate refs, insn metadata, reg metadata, and temporary bitmaps.
- `problem_SCAN`: static `df_problem` descriptor that registers the scan phase with the generic DF framework.
- `df_scan_alloc`, `df_scan_free`, `df_scan_add_problem`: lifecycle entry points for creating/removing the scan problem.
- `df_scan_blocks`, `df_bb_refs_record`, `df_insn_refs_collect`: the main scan pipeline from whole function to BB to insn.
- `df_install_ref`, `df_install_refs`, `df_refs_add_to_chains`: commit temporary refs into per-reg chains, per-insn chains, and optional dense ref tables.
- `df_get_entry_block_def_set`, `df_get_exit_block_use_set`, `df_record_entry_block_defs`, `df_record_exit_block_uses`: model conservative artificial refs at CFG boundaries.
- `df_update_entry_exit_and_calls`, `df_insn_rescan`, `df_process_deferred_rescans`: incremental maintenance hooks exposed through declarations in `df.h`.
- `df_scan_verify`, `df_insn_refs_verify`, `df_bb_verify`: consistency verification paths for incremental and full-function checking.
- File-local state: `elim_reg_set`, `regs_ever_live`, and copy flags (`copy_defs`, `copy_uses`, `copy_eq_uses`, `copy_mw`) steer scan behavior and bookkeeping.

## Control flow
- Setup starts in `df_scan_alloc`, which resets any prior scan state, allocates object pools/bitmaps, grows reg and insn tables, and initializes per-BB artificial-ref storage.
- `df_scan_blocks` is the top-level full rescan entry. It computes regular/EH artificial uses, builds entry/exit artificial refs, marks entry/exit BBs dirty, and then scans each regular basic block.
- `df_bb_refs_record` creates `df_insn_info` records, assigns local UIDs (`luid`), collects per-insn refs via `df_insn_refs_collect`, installs them, then collects and installs block-level artificial refs.
- `df_insn_refs_collect` processes note uses first (`REG_EQUAL`, `REG_EQUIV`, `REG_NON_LOCAL_GOTO`), then call-specific refs, ordinary defs from the RTL pattern, ordinary uses, conditional uses, and finally canonicalizes the temporary vectors by sorting/compressing duplicates.
- Installation is split: `df_install_ref` inserts a single ref into per-reg chains and optional dense tables, while `df_install_refs` and `df_refs_add_to_chains` build ordered per-insn/per-BB chains from vectors.
- Entry/exit maintenance is separate. `df_update_entry_block_defs` and `df_update_exit_block_uses` recompute the conservative bitmaps, rebuild artificial refs only when changed, and mark affected BBs dirty.
- `df_update_entry_exit_and_calls` bridges scan state with `regs_ever_live`: after boundary recomputation, every call insn is rescanned because call clobbers can change.
- Verification walks existing chains, marks refs via reg chains, rescans BBs/insns into temporary collections, and checks exact equality of old and newly reconstructed refs and multiword records.

## Dependencies
- Heavy dependence on `df.h` types and macros: `df_ref`, `df_insn_info`, `df_reg_info`, `df_ref_info`, `df_scan_bb_info`, `df_problem`, and global `df`.
- Uses RTL/backend infrastructure from headers such as `rtl.h`, `backend.h`, `regs.h`, `emit-rtl.h`, `calls.h`, and `function-abi.h`.
- Depends on CFG/basic-block services (`basic_block`, `FOR_EACH_BB_FN`, `FOR_BB_INSNS`, EH predicates, dominator-independent CFG flags).
- Uses GCC allocation/container primitives: `object_allocator`, `auto_vec`, `bitmap`, and bitmap obstacks.

## Integration points
- This file is the concrete implementation behind the scan-related declarations exported by `df.h`, including `df_scan_alloc`, `df_scan_blocks`, `df_bb_refs_record`, `df_recompute_luids`, `df_update_entry_block_defs`, `df_update_exit_block_uses`, `df_hard_reg_init`, `df_compute_regs_ever_live`, and `df_scan_verify`.
- Other dataflow problems consume the state it populates: `df->def_info`, `df->use_info`, per-reg ref chains, per-insn ref chains, entry/exit artificial refs, and dirty-BB markers.
- Final, reload, and prologue/epilogue logic integrate through `regs_ever_live`, hard-reg live counts, call clobber handling, and target hooks such as `targetm.extra_live_on_entry`, `have_prologue`, and `have_epilogue`.
- Debugging and dumps integrate through `problem_SCAN.dump_start_fun` and `dump_top_fun`.

## Risks
- The file is stateful and mutation-heavy: tables, chains, ids, and counts must stay consistent across full scans and incremental rescans.
- Boundary modeling is intentionally conservative; mistakes in entry/exit/use sets would poison downstream live/rd/chain results.
- Call handling is target-sensitive and tied to `regs_ever_live`; missed rescans after call-clobber changes would create stale refs.
- The ref ordering/table mode logic (`DF_REF_ORDER_*`) is subtle. Adding refs incrementally can intentionally degrade ordering to unordered modes.
- Verification relies on exact reconstruction; any new RTL form or note form must be reflected in collection logic or verification will fail.

## Test/build signals
- Strong internal checking signal: many `gcc_assert`, `gcc_checking_assert`, and dedicated `df_scan_verify` paths indicate this file is expected to be validated in checking builds.
- The presence of dump hooks (`df_scan_start_dump`, `df_scan_start_block`) suggests scan results are inspected through GCC dump infrastructure rather than unit tests local to this file.
- `problem_SCAN` is timed under `TV_DF_SCAN`, so pass-level performance is a build/runtime concern.
- No standalone tests are defined in this file; correctness signals come from successful compilation passes, DF verifiers, and checking builds.
