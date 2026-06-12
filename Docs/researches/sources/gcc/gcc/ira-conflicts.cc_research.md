# Research: sources/gcc/gcc/ira-conflicts.cc

## Purpose

`ira-conflicts.cc` builds the interference and copy-preference data that GCC's Integrated Register Allocator (IRA) consumes later during coloring and reload-time reassignment. The file has three main jobs:

- Build object-level conflict information from live ranges.
- Infer allocno-to-allocno copy relationships from moves, constraints, and shuffle-like instruction patterns.
- Propagate conflict and copy information upward through IRA's loop-region tree so later allocation decisions can reason across nested regions.

The file is effectively the bridge between earlier liveness/range construction and later allocation heuristics in `ira-color.cc`.

## Important APIs and Data Structures

### Core storage

- `static IRA_INT_TYPE **conflicts;`
  Stores compressed min/max-scoped bitsets keyed by `OBJECT_CONFLICT_ID`. This is a temporary construction table used before each object is converted into either a compact vector or a retained bitset.
- `OBJECTS_CONFLICT_P(C1, C2)`
  Checks conflict-table membership between two objects, respecting each object's min/max ID window.
- `collected_conflict_objects`
  Scratch array used when converting a temporary bitset representation into an object-local vector of conflicts.

### Key helper functions

- `record_object_conflict`
  Canonicalizes subword conflicts before setting symmetric bits in `conflicts`.
- `build_conflict_bit_table`
  Scans all live-range start/finish points and builds the temporary object conflict table, subject to `param_ira_max_conflict_table_size`.
- `allocnos_conflict_for_copy_p`
  Tests whether two allocnos can participate in copy formation by checking only their canonical lowest-order objects.
- `go_through_subreg`
  Normalizes `REG`/`SUBREG` operands and computes subword offsets for hard-register and pseudo-register tie handling.
- `process_regs_for_copy`
  Central routine for either creating an `ira_copy_t` edge between pseudos or adjusting hard-register preference costs when one side is already a hard register.
- `add_insn_allocno_copies`
  Inspects RTL instructions, recognizing direct moves, fused-pair outputs, matching constraints, and operand shuffles.
- `build_object_conflicts` and `build_conflicts`
  Materialize the final per-object conflict representation and propagate parent-region conflict bits.

### IRA/GCC types consumed heavily

- `ira_allocno_t`, `ira_object_t`, `ira_copy_t`
- `live_range_t`
- `ira_loop_tree_node_t`
- `rtx`, `rtx_insn`
- `sparseset`
- Reg-class and hard-register helpers such as `ira_reg_classes_intersect_p`, `ira_class_hard_reg_index`, `ira_register_move_cost`

## Control Flow

### Conflict construction

1. `ira_build_conflicts` calls `build_conflict_bit_table` when `ira_conflicts_p` is enabled.
2. `build_conflict_bit_table` first estimates memory usage for the object conflict table and bails out if it would exceed `param_ira_max_conflict_table_size`.
3. If the table is allowed, the function allocates per-object bitsets and walks all IRA live-range boundary points:
   - ranges starting at a point are compared against the current sparse live set,
   - intersecting register classes trigger `record_object_conflict`,
   - finishing ranges are removed after processing the point.
4. `build_conflicts` then traverses allocnos and objects, converting temporary conflict bits into either:
   - conflict vectors for sparse/profitable cases, or
   - retained bit arrays for denser cases.
5. During `build_object_conflicts`, conflicts are also propagated to parent or cap allocnos so upper loop regions inherit child-region interference.

### Copy construction

1. `ira_build_conflicts` traverses loop-tree basic blocks via `ira_traverse_loop_tree(..., add_copies, ...)`.
2. `add_copies` visits each nondebug instruction and delegates to `add_insn_allocno_copies`.
3. `add_insn_allocno_copies` recognizes:
   - simple dead-source register moves,
   - fused output pairs,
   - matching-constraint ties,
   - shuffle opportunities when an input dies and an output can reuse its register.
4. `process_regs_for_copy` either:
   - creates an `ira_copy_t` between two pseudos if they do not conflict and offsets/modes are compatible, or
   - decreases hard-register costs / conflict costs for allocnos that could profit from matching a hard-register operand.

### Finalization in the entry point

`ira_build_conflicts` orchestrates the whole phase:

1. optionally build the conflict table,
2. materialize per-object conflicts,
3. collect copies from instructions,
4. propagate copies to parent regions when regional allocation is active,
5. free temporary conflict-table storage,
6. add extra hard-register conflicts for debug mode, call-crossing allocnos, and paradoxical subreg restrictions,
7. optionally dump verbose conflict diagnostics.

## Dependencies

### Internal IRA dependencies

- `ira.h` and `ira-int.h` provide allocno/object/copy abstractions, iteration macros, cost arrays, conflict-vector helpers, loop-tree traversal, and global allocator state.
- The file depends on precomputed:
  - `ira_start_point_ranges`, `ira_finish_point_ranges`, `ira_max_point`
  - `ira_object_id_map`, `ira_objects_num`
  - allocno class/mode information and parent/cap relationships

### GCC middle-end / RTL dependencies

- `rtl.h`, `regs.h`, `insn-config.h`, `tm_p.h`, `target.h`
  supply RTL operand inspection, hard-register properties, alternative constraints, and target hooks.
- `predict.h`
  is used indirectly through BB frequency helpers such as `REG_FREQ_FROM_BB`.
- `addresses.h`
  supports address-related register/subreg reasoning.
- `sparseset.h`
  underpins the live-object working set used while sweeping live-range endpoints.

## Integration Points

- Primary producer for `ira-color.cc`:
  `ira-color.cc` later consumes `OBJECT_CONFLICT_*`, `ALLOCNO_COPIES`, hard-register preferences, and updated hard-register cost biases created here.
- Ties into loop-region allocation:
  parent/cap conflict propagation and `propagate_copies` align this phase with IRA's hierarchical region model.
- Works with earlier IRA setup:
  the file assumes live ranges, allocnos, objects, and loop-tree nodes have already been constructed.
- Affects reload quality indirectly:
  copy edges and hard-register preference costs influence both initial coloring and reload-time reassignment heuristics.

## Risks

- Memory scaling risk:
  `build_conflict_bit_table` can become too large for functions with many allocno objects, which is why it explicitly guards against `param_ira_max_conflict_table_size`.
- Canonicalization subtlety:
  the design assumes same-numbered subword conflicts can be represented through word 0 without loss for later queries; any mismatch in that invariant would distort copy legality checks.
- RTL/subreg fragility:
  `go_through_subreg` relies on compile-time-resolvable subreg layouts and will `gcc_unreachable()` if an impossible case slips through validation.
- Heuristic sensitivity:
  cost adjustments for constraint copies and shuffle copies are deliberately approximate. They bias allocation toward copy elimination, but over-biasing can distort later choices.
- Regional propagation complexity:
  parent-region conflict/copy propagation assumes consistent allocno class/object layouts across parent/cap relationships.

## Test/Build Signals

- There is no self-contained unit test in this file; correctness is signaled through successful IRA/reload behavior across GCC's RTL and codegen testsuites.
- Verbose instrumentation is available through `internal_flag_ira_verbose` and `ira_dump_file`, including:
  - conflict-table size diagnostics,
  - full conflict dumps through `print_conflicts`,
  - `ira_debug_conflicts(bool reg_p)` for stderr debugging.
- The presence of numerous `gcc_assert` and `ira_assert` checks indicates the file is expected to catch structural inconsistencies in checking builds.
- Build-time coupling is strong: the file requires a valid GCC backend environment, recognizer data, live ranges, and loop tree state. It is not independently runnable outside the compiler pipeline.
