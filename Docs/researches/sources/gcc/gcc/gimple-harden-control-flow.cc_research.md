# Research: sources/gcc/gcc/gimple-harden-control-flow.cc

## Purpose
This file implements the `hardcfr` GIMPLE pass for control-flow redundancy hardening. It instruments each visited basic block, records execution in a bitmap-like runtime structure, and inserts exit-time verification that the observed path is consistent with the CFG. It also handles special cases such as noreturn calls, escaping exceptions, tail-call-like exits, and abnormal edges.

## Important APIs/data structures
- Pass class `pass_harden_control_flow_redundancy`.
- Tail/return analysis helpers:
  - `check_returning_calls_p`
  - `hardcfr_scan_block`
  - `returning_call_p`
  - `hardcfr_sibcall_search_block`
  - `hardcfr_sibcall_search_preds`
- `chk_edges_t`: vector of edges that need pre-exit checks.
- `rt_bb_visited`: central helper class that owns instrumentation state:
  - `visited`: temporary bitmap array variable
  - `ckseq`: inline or out-of-line check sequence under construction
  - `rtcfg`: encoded CFG for out-of-line checking
  - boolean temporaries `ckfail`, `ckpart`, `ckinv`, `ckblk`
  - helper methods `vset`, `vindex`, `visit`, `check`, `insert_exit_check_in_block`, `insert_exit_check_on_edge`
- `always_throwing_noreturn_call_p`: classification helper for noreturn-via-throw patterns.

## Control flow
- `gate` rejects unsupported functions early:
  - feature disabled
  - `setjmp`-like calls
  - nonlocal gotos
  - too many basic blocks per `param_hardcfr_max_blocks`
- `execute` then:
  1. Optionally skips leaf functions if requested.
  2. Optionally creates a synthetic EH cleanup block and associates escaping throwers with it.
  3. Marks checkpoint blocks for noreturn calls, `resx`, must-tail/tail/returning calls, and post-check blocks that must already have been checked on entry.
  4. Builds an `rt_bb_visited` instance, choosing inline checking for simpler cases and an out-of-line builtin representation for larger/multi-checkpoint cases.
  5. Iterates blocks by numeric index and calls `vstd.visit` to emit per-block bit-setting plus predecessor/successor consistency logic or CFG encoding.
  6. Calls `vstd.check` to insert final verification before exiting edges or before exit-like calls, and to insert entry-edge initialization.

Inside `rt_bb_visited`:
- `vset` emits load/OR/store code plus an empty asm memory barrier to force stabilization of the visited bitmap.
- `visit` emits bit-setting at block entry and either:
  - inline checks that `bb` implies at least one visited predecessor and successor, or
  - an encoded representation of predecessor/successor masks in `rtcfg` for the builtin checker.
- `check` materializes either:
  - an out-of-line `__builtin___hardcfr_check` call plus visited clobber, or
  - inline `ckfail` computation followed by a conditional trap block.
- For abnormal edges, `insert_exit_check_on_edge` cannot insert directly, so it synthesizes PHIs and split blocks to run the check conditionally in the destination path.

## Dependencies
- Very broad dependencies across GCC middle-end subsystems: CFG, EH/exception regions, SSA, aliasing, cgraph, varpool/output, language hooks, loops, diagnostics.
- Depends on option flags and params:
  - `flag_harden_control_flow_redundancy`
  - `flag_harden_control_flow_redundancy_check_*`
  - `param_hardcfr_max_blocks`
  - `param_hardcfr_max_inline_blocks`
- Uses builtins `__builtin_trap`, `memset`, and synthesizes/declares `__builtin___hardcfr_check` if absent.

## Integration points
- Registered by `make_pass_harden_control_flow_redundancy`.
- Requires `PROP_cfg | PROP_ssa`; requests CFG cleanup at start and returns `TODO_update_ssa | TODO_cleanup_cfg`.
- Integrates with EH machinery by generating cleanup landing pads, `resx`, and EH edges.
- Integrates with dominator information and loop trees when creating blocks.
- The out-of-line mode depends on a libgcc-side checker implementation that must stay in sync with the encoded `rtcfg` format.

## Risks
- This is structurally invasive instrumentation: it mutates CFG, EH regions, abnormal-edge handling, and exit structure simultaneously.
- The custom runtime CFG encoding is a protocol boundary; mismatches with `libgcc/hardcfr.c` would silently break verification.
- Tail-call and returning-call classification is heuristic and path-sensitive; mistakes could either miss checkpoints or reject valid code paths.
- Abnormal-edge handling is particularly delicate because checks are reified through split blocks and PHIs rather than direct edge insertion.
- Performance and code size costs can be significant, especially for large CFGs or when forced into out-of-line checking.

## Test/build signals
- The file emits both `warning_at` diagnostics in `gate` and rich `dump_file` traces during instrumentation.
- It relies on GCC verifier infrastructure afterward; SSA or CFG corruption should be caught by follow-up passes.
- Build-time success is insufficient because correctness depends on runtime protocol alignment with the builtin checker and on many CFG corner cases.
- Strong test signals include dump tests for inserted checkpoints, EH-cleanup creation, abnormal-edge handling, and leaf-function/unsupported-function gating.
