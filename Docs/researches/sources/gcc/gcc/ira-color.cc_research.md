# Research: sources/gcc/gcc/ira-color.cc

## Purpose

`ira-color.cc` implements the core register-assignment logic for GCC IRA after conflicts and copy preferences have been built. Its responsibilities extend beyond a simple graph-coloring pass:

- perform regional or priority-based hard-register assignment,
- model copy-related preferences and conflict-aware costs,
- choose between hard registers and memory,
- improve allocations after the first pass,
- coordinate region/subloop interactions,
- support reload-time reassignment and spill-slot reuse.

The file is the main decision engine for turning allocnos plus conflict/cost metadata into final pseudo-to-hard-register or pseudo-to-stack outcomes.

## Important APIs and Data Structures

### Coloring-specific per-allocno state

- `struct allocno_color_data`
  Stores temporary state used only during coloring, including:
  - `in_graph_p`, `may_be_spilled_p`, `colorable_p`
  - `available_regs_num`
  - `conflict_allocno_hard_prefs`
  - bucket links for stack construction
  - `profitable_hard_regs`
  - hard-register-forest bookkeeping
  - copy-cost update records
  - thread/coalescing metadata used to group copy-related allocnos
- `ALLOCNO_COLOR_DATA(a)`
  Access macro that overlays this state on allocnos through `ALLOCNO_ADD_DATA`.

### Hard-register forest machinery

- `struct allocno_hard_regs`
  Canonical unique hard-register sets plus aggregate spill-cost weight.
- `struct allocno_hard_regs_node`
  Nodes in a forest of nested/intersecting hard-register sets. The forest is used to approximate colorability efficiently for Chaitin-Briggs style simplification.
- `struct allocno_hard_regs_subnode`
  Cached subtree conflict accounting used by `setup_left_conflict_sizes_p` and incremental updates.

### Cost-propagation machinery

- `struct update_cost_record`
  Remembers temporary copy-driven cost adjustments so they can be undone if an allocno does not receive the expected register.
- `struct update_cost_queue_elem`
  BFS-style work queue state for propagating costs through copy chains.

### Global phase state

- `coloring_allocno_bitmap`, `consideration_allocno_bitmap`
  Select allocnos being colored and allocnos that must be considered because they already hold conflicting assignments.
- `sorted_allocnos`, `sorted_copies`
  Reused scratch arrays for ordering allocnos and copy edges.
- `allocno_stack_vec`
  Simplification stack for Chaitin-Briggs coloring.
- `allocated_hardreg_p`, `allocated_callee_save_regs`, `allocated_memory_p`
  Track global consequences of assignments while estimating save/restore and spill costs.

### Exported entry points and helpers

- `ira_color`
  Main file-level entry point for allocation.
- `ira_initiate_assign` / `ira_finish_assign`
  Allocate and free shared assignment scratch state.
- `ira_reassign_conflict_allocnos`
  Secondary assignment pass after flattening/new allocnos.
- `ira_reassign_pseudos`
  Reload-time attempt to recover spilled pseudos into hard registers.
- `ira_reuse_stack_slot` / `ira_mark_new_stack_slot`
  Spill-slot sharing support.
- `ira_better_spill_reload_regno_p`
  Reload heuristic for comparing spill candidates.
- `ira_mark_allocation_change`, `ira_mark_memory_move_deletion`
  Update IRA bookkeeping when reload changes or constrains allocation decisions.

## Control Flow

### Top-level allocation path

1. `ira_color` initializes per-allocno updated costs from the base memory/class costs.
2. If `ira_conflicts_p` is true, it runs `color()`, otherwise it falls back to `fast_allocation()` for the simpler no-conflict path used in fast builds such as `-O0`.
3. `color()`:
   - initializes scratch structures via `ira_initiate_assign`,
   - performs hierarchical coloring through `do_coloring`,
   - tears down scratch state with `ira_finish_assign`,
   - then runs `move_spill_restore()` to push spill/restore placement toward less frequent boundaries when profitable.

### Regional coloring pipeline

`do_coloring()` traverses the IRA loop tree top-down and calls `color_pass` for each loop region.

Within `color_pass`:

1. it computes `coloring_allocno_bitmap` and `consideration_allocno_bitmap`,
2. allocates one `allocno_color_data` block for all allocnos involved in the region,
3. initializes thread metadata with `init_allocno_threads`,
4. calls `color_allocnos`,
5. propagates or specializes assignments between parent allocnos, caps, and subloop allocnos,
6. adjusts subloop allocno costs to reflect loop-boundary move/spill consequences,
7. frees the temporary coloring overlay.

### `color_allocnos` strategies

The file supports two allocation styles:

- `IRA_ALGORITHM_PRIORITY`
  Sort allocnos by computed priority and assign greedily with `assign_hard_reg`.
- Chaitin-Briggs style
  - build a forest of profitable hard-register sets with `form_allocno_hard_regs_nodes_forest`,
  - compute colorability / conflict-size summaries,
  - bucket allocnos into currently colorable and uncolorable sets,
  - simplify the graph via `push_allocnos_to_stack`,
  - assign while popping with `pop_allocnos_from_stack`.

After either strategy, `improve_allocation()` performs a local improvement phase that may spill some assigned allocnos to free a better register for another allocno if total modeled cost decreases.

### Hard-register choice

`assign_hard_reg` is the central decision procedure. It:

1. builds current conflict masks and starting profitable-register candidates,
2. accumulates direct hard-register costs,
3. folds in conflicts from already assigned allocnos,
4. models soft conflicts across loop boundaries via `ira_soft_conflict` and `spill_soft_conflicts`,
5. folds in copy-related conflict and preference costs via `update_conflict_hard_regno_costs` and copy-chain propagation,
6. adds callee-save / caller-save / frame-allocation effects,
7. compares the best hard-register cost against memory cost,
8. either assigns a hard register and records side effects or leaves the allocno in memory.

### Simplification and colorability

For the Chaitin-Briggs path, colorability is not computed from a plain degree count. Instead:

- profitable hard-register sets are organized into a forest,
- each allocno is attached to a forest node representing or covering its profitable set,
- `setup_left_conflict_sizes_p` summarizes how much of that register space is consumed by remaining conflicting allocnos,
- `update_left_conflict_sizes_p` incrementally updates the summary as nodes are removed from the graph.

This is the file's main optimization over naive graph coloring, because allocnos may have heterogeneous register sets and multiword requirements.

### Reload and post-pass support

After initial IRA allocation, the file remains active in later phases:

- `ira_reassign_conflict_allocnos`
  retries assignment for unassigned/new allocnos and related conflicts after flattening.
- `ira_reassign_pseudos`
  is called by reload to try to recover spilled pseudos, respecting forbidden registers and previous failed choices.
- `ira_reuse_stack_slot` and `ira_mark_new_stack_slot`
  share and track spill slots for stack-frame reduction.
- `ira_sort_regnos_for_alter_reg`
  coalesces spilled allocnos and orders pseudos for stack-slot assignment during reload.

## Dependencies

### Internal IRA dependencies

- `ira.h`, `ira-int.h`
  provide allocno/object/copy abstractions, cost arrays, loop-tree structures, preferences, caps, live ranges, and spill-slot storage.
- The file assumes conflict and copy information has already been built by `ira-conflicts.cc`.
- It also relies on loop-border cost modeling (`ira_loop_border_costs`) and many global IRA tables:
  - class-to-hard-reg mappings,
  - move costs,
  - prohibited/useful register sets,
  - per-allocno costs and preferences,
  - allocno live ranges and subloop relationships.

### GCC backend and RTL dependencies

- `target.h`, `backend.h`, `reload.h`, `cfgloop.h`, `df.h`, `regs.h`, `rtl.h`
  support target-specific save/restore costing, reload interaction, loop-edge frequencies, DF liveness queries, and hard-register semantics.
- The file uses target hooks such as:
  - `targetm.callee_save_cost`
  - `targetm.frame_allocation_cost`
  - `targetm.class_likely_spilled_p`
- It also relies on ABI information through `crtl->abi`.

## Integration Points

- Consumes conflict/copy data from `ira-conflicts.cc`.
- Feeds final allocno assignments to later IRA emission and reload logic.
- Cooperates with region formation and loop-tree traversal established elsewhere in IRA.
- Updates `ira_overall_cost`, `reg_renumber`, and spill-slot state that later passes consult.
- Exposes debugging helpers like `ira_debug_hard_regs_forest`.
- Supports both initial allocation and later correction paths, so it sits at the center of the IRA-to-reload interface.

## Risks

- Heuristic complexity:
  assignment quality depends on many interacting cost models: copy chains, conflict costs, caller/callee-save effects, soft conflicts, and loop-border costs. Small mistakes can shift global allocation behavior in non-obvious ways.
- Data-structure coupling:
  the hard-register forest, subnode index tables, and temporary allocno overlays must stay consistent with profitable-register sets and allocno class/mode assumptions.
- Regional correctness risk:
  parent/cap/subloop propagation is subtle. A mismatch between top-level and nested allocnos can cause wrong reuse decisions or misplaced spill/restore costs.
- Reload interaction risk:
  functions like `ira_mark_memory_move_deletion` explicitly freeze some spilled allocations to avoid wrong-code scenarios after reload deletes memory-memory moves.
- Scalability concerns:
  the file is large and uses repeated scans over conflicts, copies, and loop relations. The forest and cost-propagation logic exist partly to avoid more expensive naive analyses.
- Special-case sensitivity:
  there are targeted exceptions for static-chain pseudos, paradoxical subregs, setjmp-crossing spills, stack registers, and caller-save behavior. These are correctness-sensitive backend corners.

## Test/Build Signals

- The file contains many `gcc_assert`, `ira_assert`, and checking-only paths, signaling that GCC checking builds are an important validation path.
- Verbose dump support is extensive through `internal_flag_ira_verbose` and `ira_dump_file`, including:
  - hard-register forest dumps,
  - per-allocno push/pop traces,
  - thread formation traces,
  - spill/restore movement decisions,
  - secondary allocation and spill-slot assignment logs.
- `ira_debug_hard_regs_forest()` and related dump routines provide direct developer inspection points.
- There are no local unit tests in the file; correctness is verified indirectly through GCC's RTL expansion, reload, and end-to-end code-generation testsuites.
- Build integration is tight: this code requires a fully initialized IRA environment, target hooks, DF/liveness state, loop metadata, and reload infrastructure, so regressions typically surface only in compiler integration testing rather than isolated execution.
