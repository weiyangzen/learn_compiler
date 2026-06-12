# Research: sources/gcc/gcc/tree-switch-conversion.h

## Purpose
`tree-switch-conversion.h` defines the object model and pass-facing interfaces for GCC's switch-conversion and switch-lowering logic. It does not perform transformations itself; instead it codifies the cluster abstraction used to choose between simple comparisons, jump tables, and bit tests, plus the `switch_conversion` and `switch_decision_tree` classes that drive concrete lowering in the `.cc` file.

## Important APIs/Data Structures
- Cluster type system:
  - `enum cluster_type { SIMPLE_CASE, JUMP_TABLE, BIT_TEST }`
  - abstract base `cluster`
  - `simple_cluster` for one contiguous case range
  - `group_cluster` for grouped `simple_cluster`s
  - `jump_table_cluster`
  - `bit_test_cluster`
- Decision-tree helpers:
  - `min_cluster_item`
  - `case_tree_node`
  - `switch_decision_tree`
- `case_bit_test`: helper record describing one synthesized mask/target pair for bit-test lowering.
- `switch_conversion`: stateful class for array-based switch conversion. Its members capture the switch, range bounds, CFG anchors, PHI/default arrays, generated load statements, failure reason, and exponential-index-transform bookkeeping.
- Utility inline/API points:
  - `cluster::get_range`
  - `jump_table_cluster::case_values_threshold`
  - `jump_table_cluster::is_enabled`
  - `bit_test_cluster::is_enabled`
  - `switch_decision_tree::reset_out_edges_aux`
  - `release_clusters`

## Control Flow
- The header models the lowering pipeline as polymorphic cluster emission:
  - `cluster::emit` is the generic "generate GIMPLE for this case group" hook.
  - `simple_cluster` is analysis-only and never emits directly.
  - `jump_table_cluster::emit` and `bit_test_cluster::emit` are concrete lowering actions.
- `switch_decision_tree` encapsulates the generic lowering path:
  - analyze a switch
  - cluster cases
  - record PHI mappings
  - emit a balanced decision tree and any cluster-specific basic blocks
  - repair PHI operands afterward
- `switch_conversion` encapsulates the separate array-conversion path:
  - collect switch facts
  - validate range/final-block shape
  - synthesize constructor data
  - build static arrays and guarded loads
  - rewrite CFG and PHIs
- `release_clusters` centralizes ownership cleanup, which matters because most cluster objects are heap-allocated and sometimes nested.

## Dependencies
- The header assumes GCC internal types from the surrounding include context: `tree`, `basic_block`, `profile_probability`, `gswitch`, `gphi`, `gassign`, `gimple_stmt_iterator`, `vec`, `wide_int`, and `object_allocator`.
- It depends on target/parameter globals such as `param_case_values_threshold`, `targetm.case_values_threshold`, `flag_jump_tables`, and `flag_bit_tests`.
- Uses GCC dump/printing helpers through the `PRINT_CASE` macro and `print_generic_expr`.

## Integration Points
- Included by `tree-switch-conversion.cc`, which supplies the method bodies and pass registrations.
- Encodes target gating at the abstraction level: jump table and bit-test cluster classes expose `is_enabled` or profitability helpers that the implementation consults before generating CFG.
- Exposes enough class state for the implementation to carry profile data, default-edge probabilities, and CFG repair context across multiple transformation phases.

## Risks
- The header carries substantial policy in inline methods, especially `get_range`, `case_values_threshold`, and target gating. Changes here can alter profitability and legality decisions globally.
- Ownership is manual: clusters are heap-allocated and `group_cluster` destructors delete contained `simple_cluster`s. Any mismatch between construction and `release_clusters` usage risks leaks or double-frees.
- The design assumes sorted case ranges and stable `simple_cluster` semantics. If callers violate those invariants, downstream clustering and range math become incorrect.
- Because many methods are declared here but implemented elsewhere, signature or invariant drift between header and `.cc` is a practical maintenance hazard.

## Test/Build Signals
- Compile-time signals are strong: this header defines the virtual interface and pass-side data layout, so drift is caught quickly during build.
- Inline enablement helpers (`is_enabled`, `case_values_threshold`) are exercised by normal switch lowering on all targets, making target-build diversity an important validation path.
- Dump-oriented methods like `cluster::dump` and `switch_decision_tree::dump_case_nodes` expose internal decisions for regression debugging even though they are not tests by themselves.
