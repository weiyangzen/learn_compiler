# Research: sources/gcc/gcc/hw-doloop.cc

## Purpose
Implements late RTL analysis and target-callback orchestration for hardware loop optimization. It discovers `doloop_end`-style loops, reconstructs their block sets from liveness, gathers control-flow and register-usage facts, optionally reorders blocks, and then invokes target-provided optimize/fail hooks.

## Important APIs/data structures
- Public entry point: `reorg_loops(bool do_reorder, struct hw_doloop_hooks *hooks)`.
- Major helpers: `dump_hwloops`, `bb_in_loop_p`, `scan_loop`, `process_incoming_edges`, `add_forwarder_blocks`, `discover_loop`, `discover_loops`, `free_loops`, `set_bb_indices`, `reorder_loops`, `optimize_loop`.
- Core state object: `hwloop_info_d` from `hw-doloop.h`.

## Control flow
`reorg_loops` initializes DF liveness, discovers candidate loops, optionally reorders CFG layout and rediscover loops, scans each loop for structural facts, then performs depth-first optimization so innermost loops are handled first. Discovery starts at jump instructions whose end pattern matches `hooks->end_pattern_reg`, then grows loop membership by following successors where the iteration register stays live. Later passes compute incoming edges, nesting, register writes, calls/asm/jumps, and target hook invocation. Failed loops are marked bad and handed to `hooks->fail`.

## Dependencies
- Includes RTL, DF, CFG, recognition, emission, register, and dump infrastructure headers.
- Relies on DF liveness (`df_analyze`, `df_get_live_in`), CFG helpers (`forwarder_block_p`, `cfg_layout_initialize/finalize`), and target hooks supplied through `hw_doloop_hooks`.
- Uses hard-register set operations from `hard-reg-set.h`.

## Integration points
- Designed for target `machine_dependent_reorg` style passes that want to replace generic doloops with hardware-loop setup/teardown sequences.
- Requires the target to supply `end_pattern_reg`, `opt`, and `fail` callbacks.
- Interacts with CFG layout mode and dataflow recomputation when reordering is enabled.

## Risks
- Discovery is intentionally heuristic: loop membership is inferred from iteration-register liveness, so unusual CFG/register patterns may be marked bad even if a human could recognize a valid loop.
- The reordering logic is conservative and manipulates basic-block links directly; CFG-layout misuse would be high impact.
- `optimize_loop` mutates `regs_set_in_loop` after optimizing inner loops, so target hooks must tolerate inherited state from transformed children.
- `free_loops` does not free `incoming`; that vector is GC-allocated (`va_gc`) and relies on GCC memory management conventions rather than explicit release.

## Test/build signals
- No dedicated selftests in this file.
- Debug dumps gated by `dump_file` provide the main diagnostic signal during development.
- Build/runtime validation depends on target passes invoking `reorg_loops` and successfully handling discovered loops.
