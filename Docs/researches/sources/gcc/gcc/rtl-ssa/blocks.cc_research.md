# Research: sources/gcc/gcc/rtl-ssa/blocks.cc

## Purpose
- Implements construction of block-level and EBB-level RTL SSA state.
- Builds reverse-postorder block/EBB lists, places phi nodes, records artificial head/end accesses, and computes live-out barriers that keep SSA definitions movable but valid.

## Important APIs/Data Structures
- `function_info::build_info`: transient SSA-construction state, including `last_access`, `def_stack`, per-block phi metadata, and live-out memory values.
- `function_info::bb_walker`: dominator walker that drives `start_block` and `end_block`.
- `bb_info`, `ebb_info`, `ebb_call_clobbers_info`: concrete block/EBB structures whose print and dump methods are implemented here.
- Key builder methods: `calculate_potential_phi_regs`, `place_phis`, `add_phi_nodes`, `add_artificial_accesses`, `record_block_live_out`, `populate_phi_inputs`, `create_ebbs`, and `process_all_blocks`.

## Control Flow
1. `process_all_blocks` initializes `build_info`, derives an exit-block dominator, computes candidate phi registers, partitions CFG blocks into EBBs, places phis, walks the dominator tree, and finally fills phi inputs.
2. `create_ebbs` starts from reverse postorder and greedily extends EBBs through profitable single-predecessor successors chosen by `choose_next_block_in_ebb`.
3. `place_phis` computes dominance frontiers, filters candidates by live-in dataflow, and allocates pending phi-input storage per block.
4. `start_block` creates phi instructions for EBB starts, skips unreachable blocks, adds head/end artificial accesses, scans real instructions, and records live-out values.
5. `record_block_live_out` pushes register values into successor phi-input arrays, emits live-out uses where motion barriers are required, and tracks the live-out memory value.
6. `populate_phi_inputs` revisits finished blocks to connect actual `use_info` inputs to the sorted phi list and patches memory backedges.

## Dependencies
- Includes GCC CFG and dataflow headers: `df.h`, `cfganal.h`, `cfgrtl.h`, `predict.h`, and `domwalk.h`.
- Relies on `rtl-ssa/internals.h` and `rtl-ssa/internals.inl` for transient builder state and allocation helpers.
- Uses LR dataflow bitmaps (`DF_LR_IN`, `DF_LR_OUT`, `DF_LR_BB_INFO`) as the external signal for phi placement and artificial access generation.

## Integration Points
- Feeds `insns.cc` by invoking `add_insn_to_block` during block population.
- Builds the structural state consumed by `functions.cc` phi simplification and by `changes.cc` mutation logic.
- Creates the artificial instructions and phi nodes that the rest of RTL SSA treats as first-class instructions/definitions.

## Risks
- Correctness depends on GCC DF liveness being in sync with the RTL being modeled; stale DF data would misplace phis and live-out barriers.
- Unreachable blocks are intentionally left mostly empty, which keeps the model simple but makes any later code that assumes populated unreachable blocks unsafe.
- The EBB formation heuristic uses profile and fallthrough preferences; changing those heuristics changes phi placement, live-out barriers, and optimization freedom.
- Several paths rely on `gcc_assert` and `gcc_checking_assert`, so invariant drift may only be caught in checking builds.

## Test/Build Signals
- Heavy use of `gcc_assert`, `gcc_checking_assert`, and `flag_checking` shows this file is expected to be exercised under checking builds.
- The pretty-printer and dump implementations for blocks and EBBs provide direct observability for debugging construction failures.
- Successful builds of RTL SSA consumers implicitly validate this file because every `function_info` constructor calls `process_all_blocks`.
