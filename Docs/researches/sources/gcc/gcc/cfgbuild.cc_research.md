# Research: sources/gcc/gcc/cfgbuild.cc

## Purpose
`cfgbuild.cc` builds and repairs RTL control-flow graph structure. It decides where basic blocks begin and end, creates normal and exceptional outgoing edges, removes dead tablejump edges after splits, and updates edge probabilities/profile counts for newly created sub-blocks.

## Important APIs/Data Structures
- Instruction classifiers:
  - `inside_basic_block_p` accepts labels, ordinary insns, calls, jumps, and debug insns, while excluding barriers, notes, and jump-table data.
  - `control_flow_insn_p` treats jumps, sibling/noreturn calls, nonlocal-goto-capable calls, traps, and throwable insns as block terminators.
- Edge builders:
  - `make_label_edge` converts a label target into a CFG edge, guarding against un-emitted labels.
  - `rtl_make_eh_edge` queries EH landing pads and adds `EDGE_ABNORMAL`/`EDGE_EH` edges.
  - `make_edges` scans affected blocks and emits normal, tablejump, asm goto, computed-jump, return, EH, nonlocal-goto, TM, and fallthrough edges.
- Block-state machinery:
  - `enum state` with `BLOCK_NEW`, `BLOCK_ORIGINAL`, `BLOCK_TO_SPLIT`.
  - `BB->aux` is temporarily overloaded with state bits, including `BLOCK_USED_BY_TABLEJUMP`.
- Split/repair helpers:
  - `find_bb_boundaries`, `purge_dead_tablejump_edges`, `compute_outgoing_frequencies`, `update_profile_for_new_sub_basic_block`, `find_many_sub_basic_blocks`, `find_sub_basic_blocks`.

## Control Flow
- The file first classifies insns to determine whether they belong inside a block and whether they terminate control flow.
- `find_bb_boundaries` is the key splitter. It scans the insn chain of a block, tracks the latest control-transfer insn, handles labels appearing mid-block, deals carefully with `DEBUG_INSN`s and notes, splits at the right location, drops debug insns that would otherwise live between blocks, and purges dead edges after the split.
- If a split block ends in a tablejump, `purge_dead_tablejump_edges` marks actually referenced label blocks and removes stale non-EH/non-abnormal edges that no longer correspond to table entries.
- After boundary discovery, `make_edges` rebuilds outgoing edges for new or split blocks. It optionally maintains an edge-cache bitmap to avoid duplicate edges in very dense or forced-label CFGs.
- Edge construction is instruction-shape-driven:
  - `JUMP_INSN`: handles nonlocal gotos, tablejumps, computed jumps, returns, asm goto, and ordinary label jumps.
  - `CALL_INSN`: can create exit edges for sibling calls and EH/nonlocal/TM abnormal edges.
  - fallthrough is added only when the post-terminator stream actually reaches the next block or exit.
- Profile repair is incremental. `compute_outgoing_frequencies` uses explicit branch probability notes when present, otherwise guesses where necessary. Newly split blocks derive counts from incoming edge counts, but leave counts uninitialized when inputs are unreliable.
- `find_many_sub_basic_blocks` and `find_sub_basic_blocks` orchestrate split, edge rebuild, and profile update for bulk and single-block cases.

## Dependencies
- RTL internals from `rtl.h`, `emit-rtl.h`, and `stmt.h`.
- CFG services from `cfghooks.h`, `cfgrtl.h`, and `cfganal.h`.
- EH and transactional-memory metadata from `except.h` and `memmodel.h`.
- Current-function state such as `forced_labels`, `nonlocal_goto_handler_labels`, `flag_tm`, and profile status.

## Integration Points
- RTL expansion can emit labels, barriers, trap-like insns, and EH metadata that require `find_sub_basic_blocks` or `find_many_sub_basic_blocks`.
- CFG cleanup and later RTL optimizers assume these routines have rebuilt edges and probabilities consistently after insn stream mutation.
- Tablejump handling is tightly integrated with target-specific RTL generation patterns, including conditional tablejump out-of-range targets.

## Risks
- The implementation mutates both CFG and raw RTL chains; if a caller changes one without invoking these repair paths, the function becomes inconsistent.
- Debug-insn handling is delicate. The code explicitly preserves or deletes them to avoid silent CFG changes caused only by debug info placement.
- Use of `BB->aux` as temporary state means callers must not rely on persistent `aux` contents during these routines.
- Profile repair contains heuristic paths for guessed or partially missing profile data, especially when RTL expansion creates loops or new paths late.
- Dense computed-goto CFGs can be expensive; the edge cache mitigates duplicate-search cost but does not change the underlying complexity of very connected graphs.

## Test/Build Signals
- The implementation contains targeted comments for historical bugs and corner cases such as PR81030, debug-insn placement, and ARM-style tablejump patterns, indicating real regression coverage.
- Heavy use of `gcc_assert`, `gcc_unreachable`, and explicit profile-status branching suggests correctness is enforced in checking builds and profile-aware tests.
- Separate bulk and incremental repair entry points imply this file is exercised both during initial CFG formation and after late RTL transformations.
