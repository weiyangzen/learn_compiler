# Research: sources/gcc/gcc/postreload.cc

## Purpose
`postreload.cc` implements a late RTL cleanup pass that runs after register reload has completed. Its job is to remove reload artifacts, simplify hard-register data movement, fold redundant loads or copies, and rewrite some constant moves into cheaper add-based forms before later RTL cleanup.

## Important APIs/Data Structures
- `reload_cse_regs(rtx_insn *first)`: top-level driver that sequences three local optimizations: hard-register CSE, reload combine, and move-to-add rewriting.
- `reload_cse_simplify`, `reload_cse_simplify_set`, `reload_cse_simplify_operands`: inspect individual RTL instructions and try to replace operands or delete redundant sets through `cselib`.
- `reg_use`: records a tracked register use with the instruction, containing memory, use location, and reverse uid.
- `reg_state[FIRST_PSEUDO_REGISTER]`: per-hard-register state for `reload_combine`, including tracked uses, last stores, offsets, and remembered defining expressions.
- `reg_set_luid`, `reg_offset`, `reg_base_reg`, `reg_symbol_ref`, `reg_mode`: forward scan state used by `reload_cse_move2add` to remember constant or symbolic register values.
- `pass_postreload_cse`: RTL pass wrapper with gate `optimize > 0 && reload_completed`.

## Control Flow
- `pass_postreload_cse::execute` checks `dbg_cnt(postreload_cse)`, runs `reload_cse_regs`, then purges dead EH edges and cleans the CFG if non-call exceptions are possible.
- `reload_cse_regs` first runs `reload_cse_regs_1`, then `reload_combine`, then `reload_cse_move2add`; with `flag_expensive_optimizations` it may re-run combine and CSE if move rewriting changed code.
- `reload_cse_regs_1` initializes `cselib` and alias analysis, walks basic blocks, tracks implicit sets from predecessor branches, simplifies instructions, and notices CFG changes caused by deletion.
- `reload_combine` scans instructions backwards using reverse linear uids, records register uses through `reload_combine_note_use`, tries to fold constant-address patterns, and adjusts internal uid bookkeeping when it inserts or moves instructions.
- `reload_cse_move2add` scans forward, invalidates stale knowledge on stores, labels, autoinc, and calls, then rewrites moves from constants or symbolic addresses into cheaper add2/add3 forms when cost checks and machine patterns allow it.

## Dependencies
- Heavy RTL and backend coupling through `rtl.h`, `emit-rtl.h`, `recog.h`, `optabs.h`, `regs.h`, `tm_p.h`, and `function-abi.h`.
- CFG maintenance through `cfghooks.h`, `cfgrtl.h`, `cfgbuild.h`, and `cfgcleanup.h`.
- Value tracking and alias reasoning through `cselib.h` and `df.h`.
- Hot/speed heuristics through `predict.h`, specifically `optimize_bb_for_speed_p`.
- Pass registration through `tree-pass.h` and debug throttling through `dbgcnt.h`.

## Integration Points
- Exported to the pass pipeline through `make_pass_postreload_cse`.
- Assumes `reload_completed` and operates on fully allocated hard registers rather than pseudos.
- Calls `delete_insn_and_edges`, `purge_all_dead_edges`, and `cleanup_cfg`, so it can materially alter CFG shape after instruction simplification.
- Preserves stack-adjustment recovery by adding `REG_EQUAL` notes when stack-pointer increments are rewritten into register copies.
- Uses target capabilities such as `have_add2_insn`, address validity checks, and register mode-change rules, so behavior is target-dependent.

## Risks
- The file relies on delicate local validity checks around RTL mutation; mistakes can invalidate notes, debug locations, or machine recognition.
- `reload_combine` tracks only a bounded number of uses (`RELOAD_COMBINE_MAX_USES`), so complex usage patterns degrade to “unknown” and may miss profitable rewrites.
- Label boundaries and calls intentionally invalidate state; missing an invalidation would create unsound substitutions across control-flow or ABI clobber points.
- Cost-based rewrites depend on machine descriptions and addressing legality, so target-specific corner cases are a primary regression surface.

## Test/Build Signals
- Registered as pass `"postreload"` with timevar `TV_RELOAD_CSE_REGS` and `TODO_df_finish`, which signals this is a normal scheduled RTL optimization stage.
- Gated by `reload_completed`, so builds that skip or alter reload sequencing would change reachability of this pass.
- No local selftests are present in the file; the strongest built-in signal is whether later RTL verification and CFG cleanup succeed after the mutations.
