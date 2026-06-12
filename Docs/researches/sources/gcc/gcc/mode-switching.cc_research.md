# Research: sources/gcc/gcc/mode-switching.cc

## Purpose
This file implements GCC's RTL mode-switching optimization pass. Its job is to find instructions that require specific processor modes for a target-defined "entity", propagate those requirements across the CFG, and emit the minimum practical set of mode-transition instructions. It is compiled only when `OPTIMIZE_MODE_SWITCHING` is enabled and is exposed as the `mode_sw` RTL pass.

## Important APIs/Data Structures
- `struct seginfo`: per-segment record for a mode requirement, carrying `prev_mode`, `mode`, insertion point `insn_ptr`, `next`, and `regs_live` so target hooks can emit transitions with accurate live-hard-register context.
- `struct bb_info`: per-basic-block state for one entity, including the segment list, temporary propagation state in `computing`, and derived `mode_in`, `mode_out`, and `single_succ`.
- `targetm.mode_switching.*` hooks: this file is mostly a generic framework around target policy. Important hooks are `needed`, `after`, `emit`, `entry`, `exit`, `priority`, `backprop`, `confluence`, and `eh_handler`.
- `mode_confluence`: merges competing incoming mode facts, delegating to a target hook when mutually exclusive-mode assumptions are not valid.
- LCM/dataflow utilities: `pre_edge_lcm_avs`, `df_simple_dataflow`, `df_get_live_in/out`, and `commit_edge_insertions` are the core external APIs used to place transitions and commit CFG edits.
- `pass_mode_switching` / `make_pass_mode_switching`: pass wrapper that runs `optimize_mode_switching()` and finishes DF information with `TODO_df_finish`.

## Control Flow
`optimize_mode_switching()` is the driver. It first enumerates target entities enabled by `OPTIMIZE_MODE_SWITCHING(e)`, allocates one `bb_info` array per active entity, and optionally splits entry/exit edges when the target requires explicit entry or exit modes.

It then runs DF analysis and scans every basic block. During this scan it builds `seginfo` chains by asking `targetm.mode_switching.needed` whether an instruction requires a mode change, tracking live hard registers across the block with `reg_dies` and `reg_becomes_live`. Transparent blocks still receive a placeholder segment so every block participates in later placement.

If the target provides `backprop`, the pass runs several dataflow phases. `forward_confluence_n` and `forward_transfer` establish incoming and outgoing modes for transparent regions. `single_succ_confluence_n` computes whether all successors converge on one required mode. `backprop_confluence_n` and `backprop_transfer` then try to pull profitable transitions backward into transparent predecessors when the target says a direct edge transition is undesirable or when a common successor mode can be anticipated cheaply.

After per-entity facts are built, the pass converts transparency, anticipatability, and computing sets into bitmaps and feeds them to `pre_edge_lcm_avs`. The resulting insertion/deletion sets determine where edge-based transitions should happen. `commit_mode_sets()` materializes pending edge sequences through `targetm.mode_switching.emit`, while a final per-block walk emits in-block transitions before the recorded segment instructions. If any emitted transition introduces jumps, `find_many_sub_basic_blocks` repairs block boundaries. Edge insertions and CFG cleanup are committed at the end.

## Dependencies
- RTL and CFG infrastructure: `rtl.h`, `emit-rtl.h`, `cfgrtl.h`, `cfganal.h`, `cfgbuild.h`, `cfgcleanup.h`.
- Dataflow and liveness: `df.h`, `regs.h`, `hard register` operations via macros and helpers.
- LCM placement: `lcm.h`.
- Target interface: `target.h`, `tm_p.h`, and `insn-attr.h`.
- Pass framework: `tree-pass.h`.

## Integration Points
- Runs as an RTL optimization pass named `mode_sw`.
- Depends on target backends implementing the `mode_switching` hook family correctly; the generic pass does not know target semantics itself.
- Uses DF live-in/live-out sets to pass accurate liveness to `emit`, so integration with register allocation and late RTL analyses matters.
- Mutates the CFG by splitting entry/exit edges, inserting instructions on edges, and possibly creating new sub-basic-blocks when emitted code contains jumps.

## Risks
- Correctness depends heavily on target hooks being internally consistent. A bad `needed`, `after`, `confluence`, or `backprop` implementation can create contradictory mode facts or invalid transitions.
- Abnormal and exception-related edges are treated conservatively. Missed target-specific cases around EH paths could leave unnecessary transitions or incorrect assumptions about transparency.
- The code assumes specific insertion positions around return-value copies in `create_pre_exit`; comments explicitly note that some assumptions do not hold after reload/scheduling.
- CFG mutation is substantial. Emitting jumps during transition creation forces block re-discovery and can interact poorly with later passes if cleanup is incomplete.

## Test/Build Signals
- File is gated by `#ifdef OPTIMIZE_MODE_SWITCHING`; builds for targets without that support skip the implementation.
- The pass wrapper advertises `TODO_df_finish`, signaling that dataflow state is intentionally consumed and then finalized after execution.
- `dump_file` logging includes transition calculation and emitted transition sites, which is the main built-in debugging signal for validating behavior on target test cases.
- Assertions such as `gcc_assert` around abnormal edges, basic-block notes, and entry/exit hook consistency indicate expected invariants that backend tests should exercise.
