# Research: sources/gcc/gcc/shrink-wrap.cc

## Purpose
This file implements GCC's shrink-wrapping optimizations for RTL CFGs. Its goal is to move prologue and epilogue work off cold or unnecessary paths so stack-frame setup and callee-save handling execute only where needed, including a more advanced mode that shrink-wraps separate target-defined prologue/epilogue components.

## Important APIs/data structures
- `requires_stack_frame_p(rtx_insn *, HARD_REG_SET, HARD_REG_SET)`: classifies whether an instruction must execute with a fully established frame/prologue.
- `try_shrink_wrapping(edge *entry_edge, rtx_insn *prologue_seq)`: main classic shrink-wrap pass.
- `use_shrink_wrapping_separate()` and `try_shrink_wrapping_separate(basic_block)`: gate and run component-wise shrink wrapping.
- Internal helpers include `prepare_shrink_wrap`, `move_insn_for_shrink_wrap`, `live_edge_for_reg`, `can_get_prologue`, `can_dup_for_shrink_wrapping`, and `handle_simple_exit`.
- Separate-mode logic depends on per-block auxiliary state, bitmaps/sbitmaps of components, and target hooks under `targetm.shrink_wrap`.

## Control flow
- Early helpers attempt to sink simple hard-register moves out of the entry block when only one successor path needs them, exposing more opportunities for later prologue motion.
- `try_shrink_wrapping` rejects unsupported situations first, computes which hard registers the prologue uses/clobbers/sets up, finds the nearest common dominator of all blocks that truly require the frame, and then rewrites CFG paths so blocks that avoid the prologue can exit via `simple_return`.
- The pass duplicates blocks where necessary to separate paths with and without a prologue, while respecting edge complexity, liveness, and code-size limits.
- Separate shrink wrapping asks the target for independently wrappable components, computes dataflow and dominance/post-dominance, decides where each component is needed, spreads/minimizes placements, emits common heads/tails when possible, and finally inserts residual prologue/epilogue sequences on edges or in blocks.

## Dependencies
- Deeply tied to GCC RTL backend infrastructure: CFG RTL hooks, dataflow (`df`), hard-register liveness, target hooks, ABI descriptions, instruction lengths, note/jump emission, and dominance analysis.
- Uses target hooks such as `targetm.have_simple_return`, `targetm.set_up_by_prologue`, and the `targetm.shrink_wrap.*` family.
- Relies on `crtl`, `cfun`, and profile/exception metadata to decide legality.

## Integration points
- Runs in the RTL backend after prologue shape is known enough to reason about but before final emission is frozen.
- Integrates with dataflow, block duplication, edge splitting, debug temp insertion, and target-specific prologue/epilogue generation.
- Separate-mode hooks let targets expose finer-grained save/restore components for better path-sensitive placement.

## Risks
- Correctness is highly target- and ABI-sensitive; wrong liveness or clobber modeling can misplace prologue work and generate invalid unwind or register state.
- CFG rewriting is complex: edge splitting, duplication, and special-case exits must preserve frequencies, partitions, and debug information.
- There are explicit fallbacks when `df_live` is unavailable or edges are abnormal/complex, so optimization coverage is intentionally conservative.
- The file is large and stateful, making regressions likely if dominance/dataflow invalidation is not handled carefully around edits.

## Test/build signals
- `SHRINK_WRAPPING_ENABLED` depends on `flag_shrink_wrap` and `targetm.have_simple_return()`.
- Separate mode additionally requires `flag_shrink_wrap_separate`, speed optimization, and target support.
- Dump output throughout the pass is a key debugging/build signal for backend developers validating placement decisions.
