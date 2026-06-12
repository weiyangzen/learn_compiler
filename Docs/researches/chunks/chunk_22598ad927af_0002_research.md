# Chunk Research: chunk_22598ad927af_0002

Source path: `sources/gcc/gcc/analyzer/region-model.cc`  
Line range: 8833-9564

## Scope And Role

This chunk is entirely inside the `#if CHECKING_P` selftest tail of `region-model.cc`, in namespace `ana::selftest`. It covers the end of `test_state_merging`, then defines and registers selftests for constraint merging, widening constraints, loop-iteration convergence, malloc pointer constraints, variable/array value modeling, pointer dereference modeling, heap and stack allocation modeling, and `svalue::involves_p`.

The chunk does not define production analyzer APIs. Instead, it is regression coverage for production APIs on `region_model`, `region_model_manager`, `region`, `svalue`, `widening_svalue`, and related GCC tree helpers.

## APIs Exercised

- `region_model::can_merge_with_p` is exercised heavily at lines 8841, 8856, 8867, 8893, 8926, 8945, 8982, 9136, 9151, 9172, and 9180. These tests verify successful merges for shared placeholder values, contradictory-but-mergeable constraints, cast regions/views, stack-frame references, local-to-global pointers, shared range constraints, and loop widening states.
- `region_model::eval_condition` and condition assertion macros validate inferred truth values after merges and constraints. Examples include `x == y` after shared-placeholder self-merge at lines 8844-8846, retained common constraints at lines 8984-8992, loop bounds at lines 9142-9147 and 9155-9159, and malloc pointer nullness at lines 9206-9216.
- `region_model::add_constraint` appears in merge and widening scenarios at lines 8853-8865, 8968-8976, 9143, and 9211. The chunk checks that common constraints survive merging while path-specific constraints are dropped, and that adding non-null to one pointer representation propagates through cast-equivalent pointers.
- `region_model::get_lvalue`, `get_rvalue`, and `set_value` are used throughout to build model bindings for globals, parameters, arrays, pointer dereferences, heap regions, and alloca regions.
- `region_model_manager` factory APIs are tested indirectly and directly: `get_cast_region`, `get_or_create_constant_svalue`, `get_or_create_widening_svalue`, `get_or_create_unknown_svalue`, `get_ptr_svalue`, `get_symbolic_region`, and `get_or_create_initial_value`.
- Region and svalue query APIs are checked: `region::get_offset`, `region::get_parent_region`, `region::get_kind`, `svalue::get_kind`, `svalue::maybe_get_constant`, `svalue::maybe_get_region`, `svalue::maybe_undo_cast`, `svalue::involves_p`, and `widening_svalue::eval_condition_without_cm`.
- Allocation and lifetime APIs are covered by `get_or_create_region_for_heap_alloc`, `create_region_for_alloca`, `get_capacity`, `push_frame`, and `pop_frame`.
- The final dispatcher `analyzer_region_model_cc_tests` at lines 9519-9556 registers this chunk's selftests along with earlier selftests from the same file.

## Control Flow

The chunk begins inside `test_state_merging`, whose setup and early cases are outside this line range. The visible tail has independent scoped blocks:

- Lines 8833-8847 complete a self-merge case where globals `x` and `y` share one `placeholder_svalue`; the merged model must remain equal to the input and preserve `x == y`.
- Lines 8849-8868 merge models with contradictory constraints on `x` and constants `42`/`113`; the assertions only require merge success.
- Lines 8870-8877 record TODOs for missing negative and heap/value-combination merge coverage.
- Lines 8879-8894 test merging of a model that binds a cast/view region of `x` to `&y`.
- Lines 8896-8929 test a model with an older stack frame pointer referring to a local in a newer frame; canonicalization before and after merge is required for equality.
- Lines 8931-8947 test a stack-local pointer to a global.

The subsequent functions are single-path selftests:

- `test_constraint_merging` builds two models with one shared range constraint set and one unique constraint each, merges them, and verifies only the shared `0 <= x < n` facts remain known.
- `test_widening_constraints` constructs an ascending widening value from `0` to `1` and checks direct comparison results against `-1`, `0`, `1`, and `256` for `<`, `<=`, `>`, `>=`, `==`, and `!=`.
- `test_iteration_1` simulates a simple loop PHI sequence by merging `i = 0`, `i = 1`, an `i < 256` constrained widening value, and `widening + 1`. The control flow is encoded as successive model states rather than actual CFG traversal.
- `test_malloc_constraints` creates a heap allocation pointer in `p`, copies it to differently typed `q`, confirms nullness is initially unknown, then adds `p != NULL` and expects both `p` and `q` to become known non-null.
- `test_var`, `test_array_2`, `test_mem_ref`, and `test_POINTER_PLUS_EXPR_then_MEM_REF` are direct modeling smoke tests for scalar variables, array elements, `MEM_REF`, and `POINTER_PLUS_EXPR` followed by `MEM_REF`.
- `test_malloc` and `test_alloca` verify capacity tracking for heap and stack allocations; `test_alloca` additionally verifies stack-pop poisoning.
- `test_involves_p` checks recursive involvement relationships between initial pointer values and symbolic pointee initial values.
- `analyzer_region_model_cc_tests` calls all selftests in fixed order.

## State And Data

The state is local to selftest functions:

- Each test creates a fresh `region_model_manager` and one or more `region_model` instances, so bindings and symbolic IDs are isolated per test except where an input model is copied.
- Model state under test includes bindings from regions to `svalue`s, constraint-manager facts, stack-frame regions, heap/alloca regions, region capacities, and poisoned values after frame teardown.
- GCC `tree` nodes are built to represent globals, parameters, constants, address expressions, array references, pointer arithmetic, memory references, and arithmetic expressions.
- `placeholder_svalue` objects are stack-local objects passed by pointer into model bindings in the selftest. Their lifetime is sufficient for each scoped test, but they are not owned by the model.
- `test_region_model_context` instances collect diagnostics for selftests and provide context to APIs that can report issues.

## Dependencies

This chunk depends on earlier declarations and helper definitions in `region-model.cc` and analyzer headers:

- `assert_region_models_merge`, `build_global_decl`, `make_fndecl`, `test_region_model_context`, and the selftest assertion macros are defined outside this slice.
- The start of `test_state_merging` is outside this chunk and defines shared trees such as `int_42`, `int_113`, `x`, `y`, `z`, `p`, `addr_of_y`, `addr_of_z`, `test_fndecl`, parameter `a`, `addr_of_a`, parameter `q`, `mgr`, and `point`.
- Production behavior lives earlier in the file and related analyzer classes: `region_model`, `region_model_manager`, `constraint_manager`, `svalue` subclasses, `region` subclasses, stack-frame management, heap/alloca region creation, and symbolic offset calculation.
- The test uses GCC tree-building APIs and global type nodes such as `integer_type_node`, `ptr_type_node`, `char_type_node`, `size_type_node`, `integer_zero_node`, `integer_one_node`, `build_int_cst`, `build_pointer_type`, `build_array_type`, `build_index_type`, `build1`, `build2`, and `build4`.
- `INT_TYPE_SIZE`, `ptr_mode`, `UNKNOWN_LOCATION`, `DECL_CONTEXT`, `DECL_STRUCT_FUNCTION`, and `allocate_struct_function` come from GCC core infrastructure.

## Risks And Edge Cases

- Lines 8870-8877 explicitly identify incomplete merge test coverage. There is a TODO for at least one non-mergeable case in this area and broader missing coverage for heap-region and value-merging combinations.
- The contradictory-constraint merge tests at lines 8849-8868 only assert that merging succeeds; they do not verify exactly which constraints survive or are discarded.
- The view/cast-region merge case at lines 8879-8894 asserts merge success but does not assert equality with the original model, leaving the exact expected merged state implicit.
- Stack-frame pointer tests rely on canonicalization to compare models. This suggests model equality can be sensitive to symbolic identity/order when frame regions and cross-frame pointers are involved.
- `test_widening_constraints` uses `const supernode *snode = nullptr`, so it checks value semantics without a real CFG point. Behavior tied to real supernode identity is not covered here.
- `test_iteration_1` manually simulates loop-state merges rather than driving `handle_phi`, edge updates, or exploded-graph traversal. It covers convergence-sensitive model operations but not the full analyzer control-flow machinery.
- `test_array_2` expects imprecise invalidation: assigning `arr[i]` invalidates concrete `arr[0]`, and assigning `arr[0]` invalidates symbolic `arr[i]`. This is conservative and can hide precision loss.
- Pointer nullness propagation in `test_malloc_constraints` depends on cast-equivalence of pointers to the same heap region; typed-null handling is represented with a `ptr_type_node` zero even when checking `q` of `char *` type.
- `test_alloca` only checks that `p` becomes an `SK_POISONED` value after popping the frame. It does not verify the poison kind in this chunk.

## Unresolved Cross-Chunk References

- The opening part of `test_state_merging` is required to understand the variables used at lines 8833-8947 and the earlier merge cases this tail completes.
- Implementations of `region_model::can_merge_with_p`, `canonicalize`, `add_constraint`, `eval_condition`, `set_value`, `get_rvalue`, allocation helpers, and stack-frame operations are outside this chunk.
- Definitions of `widening_svalue::eval_condition_without_cm`, `svalue::involves_p`, region offset computation, and symbolic region creation are outside this chunk.
- The selftest macros and helper assertions resolve through `region-model.h` and GCC selftest infrastructure, not this slice.
- The final dispatcher references many earlier selftest functions at lines 9522-9544 that are defined in earlier chunks of the same file.
