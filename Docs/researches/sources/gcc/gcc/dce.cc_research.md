# Research: sources/gcc/gcc/dce.cc

## Purpose
`dce.cc` implements GCC's RTL dead-code elimination passes. It contains two major strategies: a use-def-chain-based DCE pass (`ud_dce`) and a faster liveness-driven pass (`rtl_dce`), plus a word-level variant used by DF live-range machinery. The file is responsible both for deciding which instructions are deletable and for safely removing them while preserving CFG and debug information invariants.

## Important APIs/data structures
- Entry points: `run_word_dce`, `run_fast_df_dce`, `run_fast_dce`, `make_pass_ud_rtl_dce`, `make_pass_fast_rtl_dce`.
- Core predicates/helpers: `deletable_insn_p`, `can_delete_call`, `find_call_stack_args`, `mark_insn`, `marked_insn_p`, `delete_unmarked_insns`.
- Global state: `df_in_progress`, `can_alter_cfg`, `worklist`, `marked`, plus temporary bitmap obstacks for fast DCE.
- Fast-DCE block processors: `word_dce_process_block` and `dce_process_block`.
- DF and debug helpers: `mark_artificial_uses`, `mark_reg_dependencies`, `reset_unmarked_insns_debug_uses`.

## Control flow
All variants start with `init_dce`, which ensures required DF problems are available, runs `df_analyze`, configures whether CFG changes are allowed, and allocates the `marked` bitmap. `prescan_insns_for_dce` then walks blocks in reverse and marks instructions that are inherently needed or that store to non-register destinations.

The slower UD-based pass (`rest_of_handle_ud_dce`) builds UD chains, marks artificial uses, and propagates necessity backward through `mark_reg_dependencies` by chasing def chains from each used register. Once the worklist drains, it fixes debug uses, drops chain problems to avoid dangling one-way links, and deletes all unmarked instructions.

The fast pass (`fast_dce`) instead iterates over blocks in DF postorder using liveness sets. For each block, `dce_process_block` or `word_dce_process_block` scans instructions backward, marks an instruction if any def is live, simulates defs/uses into a local live set, and emits debug temporaries for values that die before later debug binds. If block entry liveness changes, predecessors are rescheduled. When a fixed-point iteration reveals deletions that require dataflow recomputation, the pass deletes unmarked insns, reruns the relevant LR problem, and repeats.

Deletion is centralized in `delete_unmarked_insns`, which removes dangling `REG_EQUAL`/`REG_EQUIV` notes, preserves certain frame-related noop moves as `USE`s, optionally cleans the CFG after dead-call deletion, and is itself gated by `dbg_cnt(dce)`.

## Dependencies
- Heavy dependence on RTL and DF infrastructure: `rtl.h`, `df.h`, `cfgrtl.h`, `cfgbuild.h`, `cfgcleanup.h`, `rtl-iter.h`.
- Uses exception and calling-convention knowledge from `memmodel.h`, `tm_p.h`, `predict.h`.
- Interacts with value-tracking/debug-temp support through `valtrack.h`.
- Debug counters come from `dbgcnt.h`.

## Integration points
- Registered as standard RTL passes through `tree-pass.h` pass objects.
- Consumes DF problems such as LR, word LR, and UD chains; `run_fast_df_dce` is explicitly invoked as a side effect while DF live data is being computed.
- Cooperates with CFG cleanup (`delete_unreachable_blocks`, `cleanup_cfg`) and dominance info when dead calls are removed.
- Debug-info maintenance is integrated via debug insn rescanning and temp insertion.

## Risks
- The file explicitly documents a miscompile risk when debug counters interrupt coupled deletions, especially for pure/const calls with `ACCUMULATE_OUTGOING_ARGS`.
- Call deletion is subtle: `find_call_stack_args` must prove all argument stores are found and removable, otherwise stack state can be corrupted.
- Fast and slow modes have different capabilities; using the wrong mode around DF recomputation or CFG mutation can leave stale analysis.
- Debug-insn repair is partial by design; some value provenance is replaced with `UNKNOWN_VAR_LOC`.

## Test/build signals
- Pass gates require optimization flags and debug-counter conditions (`dce_ud`, `dce_fast`).
- Assertions guard assumptions about artificial defs, call structure, and bitmap invariants.
- Integration signals include DF dumps, dump-file traces, and broad RTL regression coverage rather than local unit tests.
