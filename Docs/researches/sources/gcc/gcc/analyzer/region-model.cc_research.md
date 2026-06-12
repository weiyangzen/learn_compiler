# Research: sources/gcc/gcc/analyzer/region-model.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_ad70a7dcc74c_0001: lines 1-8832
- chunk_22598ad927af_0002: lines 8833-9564

## Synthesized Findings

### chunk_ad70a7dcc74c_0001 lines 1-8832

# Chunk Research: chunk_ad70a7dcc74c_0001

Source path: `sources/gcc/gcc/analyzer/region-model.cc`  
Line range: 1-8832

## Scope

This chunk covers nearly all of `region-model.cc`: the analyzer region-model implementation, diagnostics emitted from model operations, call/return/frame handling, store access helpers, constraint evaluation and insertion, null-terminated string scanning, dynamic allocation extent tracking, infoleak checking, merge support, engine boilerplate, and the beginning of the `CHECKING_P` selftests. The file has 9564 lines; this chunk stops inside `selftest::test_state_merging`, so later selftests and the selftest registration logic are outside this chunk.

## Main APIs and Responsibilities

The file is compiled under `#if ENABLE_ANALYZER` and mostly lives in namespace `ana`.

Important APIs implemented in this chunk:

- Debug/printing helpers: `dump_tree`, `dump_quoted_tree`, `print_quoted_type`, `print_expr_for_user`.
- `region_to_value_map`: assignment, equality, dumps, JSON, text-art widget generation, intersection-style merge, and purge of mappings involving a specific `svalue`.
- `exception_node`: equality, dumps, JSON/widget generation, type discovery from typeinfo, and reachability contribution for exception svalues.
- `region_model`: construction/copy/assignment/destruction, equality/hash, dumps, JSON/widgets, validation, canonicalization, loop replay fixup, statement handling, calls, returns, lvalue/rvalue lookup, store reads/writes, constraints, stack frames, allocation regions, dynamic extents, reachability, merging, and diagnostics.
- `region_model_context` and simple context variants: diagnostic warning plumbing, noop context methods, and decorator forwarding.
- `model_merger`: diagnostic dumps, mergeability checks against external state-machine state, and tracking widening svalues whose meaning changed during merge.
- `rejected_constraint` subclasses: dumping rejected operator/default/range constraints.
- `engine`: construction and manager stats logging.
- Selftest helpers and tests from `namespace ana::selftest`, beginning around line 7430 and ending in this chunk inside `test_state_merging`.

## State Modeled

`region_model` owns or references these core state components:

- `m_mgr`: shared `region_model_manager`; all compared/merged models must use the same manager.
- `m_store`: memory bindings by base region, including touched/escaped state and unknown-call effects.
- `m_constraints`: heap-owned `constraint_manager`, copied/deleted explicitly.
- `m_current_frame`: top `frame_region` for stack modeling.
- `m_thrown_exceptions_stack` and `m_caught_exceptions_stack`: vectors of `exception_node`.
- `m_dynamic_extents`: `region_to_value_map` of dynamic allocation/alloca/VLA sizes in bytes.

Important derived state:

- Reachability from globals, escaped clusters, locals with store clusters, exception stack nodes, and optional extra/uncertain svalues.
- Region existence for stack-frame descendants after `pop_frame`.
- Implicit initial values for unbound regions, with globals treated differently when analyzing from `main`, when readonly, or after unknown external calls.

## Control Flow

Statement dispatch starts in `region_model::on_stmt_pre`. Most CFG-relevant GIMPLE statement kinds are no-ops there; assignments call `on_assignment`, asm calls `on_asm_stmt`, calls use `on_call_pre`, and returns use `on_return`. Unexpected GIMPLE codes cause `internal_error`.

Assignments flow through `get_gassign_result` when expressible as `set_value(lhs_region, svalue)`. It handles constants, lvalue/rvalue expressions, pointer arithmetic, pointer difference, unary/binary ops, comparison folding, shift-count diagnostics, division-by-zero path termination, and vector ops as unknown. `on_assignment` then checks poison and writes to the store. `CONSTRUCTOR` handles clobbers, zero-fills, and vector element initialization; `STRING_CST` is bound directly through the store.

Call handling is split:

- `on_call_pre` handles argument poison checks, `IFN_DEFERRED_INIT` as analyzer no-op, known internal functions, known functions, unknown function pointer/null-call diagnostics, default LHS setup, pure/const/builtin/no-body decisions, and possible exception bifurcation.
- `on_call_post` runs known-function post hooks, deallocation calls via `*dealloc`, or `handle_unrecognized_call` when pre-call analysis reported unknown side effects.
- `handle_unrecognized_call` computes recursively reachable/mutable regions from globals, escaped clusters, and pointer args; notifies state machines of unknown changes; marks escaped clusters; calls `store::on_unknown_fncall`; and drops dynamic extents for mutably reachable bases.

Interprocedural flow:

- `update_for_gcall` evaluates caller arguments and pushes a callee frame.
- `push_frame` creates the new frame, maps actual args to callee params/default SSA names, handles variadic args, initializes return-by-reference result SSA, and for top-level entrypoints marks pointer params escaped and applies `nonnull` constraints.
- `on_return` writes a returned expression into `DECL_RESULT`.
- `update_for_return_gcall` and `pop_frame` copy return values back to caller LHS, notify state machines, pop `m_current_frame`, unbind old-frame descendants, poison pointers into popped-stack regions, and publish analyzer frame-pop events.
- `replay_call_summary` maps summary store/constraints/dynamic extents back to caller regions/svalues.

## Memory and Value Modeling

`get_lvalue_1` maps trees to regions for arrays, bit fields, `MEM_REF`, functions, labels, globals, locals/SSA/params/results, component refs, and string constants. Locals are resolved by `path_var` stack depth. `get_lvalue` adds type compatibility checks.

`get_rvalue_1` maps expressions to svalues: address expressions become pointer svalues; bit ranges become `bits_within_svalue`; decls/SSA/array refs/mem refs read the store; constants become constant svalues; pointer/binary/unary expressions become symbolic operation svalues; hard-register vars and unsupported expressions become unknown. `get_rvalue` checks type compatibility and then invokes `check_for_poison`.

Store reads:

- `get_store_value` checks region readability, constant-pool decl values, direct bindings, string constant bytes, string casts, globals, and initial values.
- `get_initial_value_for_global` uses actual initializer values from `main` paths or readonly globals, but can return unknown for public mutable globals after an unknown call.
- `read_bytes`, `write_bytes`, and `copy_bytes` use sized regions and participate in poison/OOB diagnostics.
- `fill_region`, `zero_fill_region`, `clobber_region`, `purge_region`, and `mark_region_as_unknown` forward to `store` with appropriate write checks and uncertainty handling.

Access checks:

- `check_region_access` combines taint checks, bounds checks, and write-protection checks.
- `check_for_writable_region` warns on writes to function regions, labels, readonly globals, and string literals.
- `region_exists_p` detects references into popped stack frames.
- `deref_rvalue` converts pointer svalues to regions, adds a nonnull constraint by default, handles `POINTER_PLUS_EXPR` as offset regions, reports poisoned pointer dereferences when possible, and otherwise creates symbolic regions.

## Constraint Logic

`eval_condition(const svalue *, op, const svalue *)` first rejects floating-point reasoning, unwraps unmergeable values, handles identical svalues, region-pointer comparisons, constant comparisons, comparisons against zero, initial-param versus stack-address inequality, widening values, structural equality/symbolic greater-than, `range_op` folding, cast unwrapping, and finally delegates to `constraint_manager`.

`add_constraint` has tree and svalue overloads. It rejects contradictory constraints, avoids imprecise constraints during infinite-loop checks, extracts implied inner constraints from boolean/comparison binops via `add_constraints_from_binop`, stores constraints in `constraint_manager`, notifies the context via `on_condition`, and drops dynamic extents for regions constrained equal to null.

Representative-tree APIs (`get_representative_path_var`/`get_representative_tree`) reconstruct user-facing trees for svalues and regions by consulting store bindings and recursing through casts, region pointers, subvalues, binops, fields, elements, symbolic regions, offsets, casts, functions, labels, decls, and strings.

## Diagnostics Implemented Here

Diagnostics and notes/events visible in this chunk include:

- `undefined_ptrdiff_diagnostic`: pointer subtraction between unrelated non-symbolic base regions; emits CWE-469 and region creation events.
- `div_by_zero_diagnostic`: division/modulo by zero, including path event wording for propagation through calls/returns/copies/uses.
- Poisoned value warnings through `check_for_poison`, with special false-positive suppressions for optimized short-circuit bool temporaries and `IFN_DEFERRED_INIT`.
- `exception_thrown_from_unrecognized_call`: custom edge modeling for possible exceptions from external/no-body calls.
- `jump_through_null`: null function pointer call diagnostic and path termination.
- Attribute notes for `format`, `access`, and `null_terminated_string_arg`.
- `dubious_allocation_size`: warns when assigning an allocated buffer to an incompatible pointee type size; emits CWE-131 and SARIF properties.
- `float_as_size_arg`: warns when dynamic allocation size expressions involve floating-point values.
- `exposure_through_uninit_copy`: warns for copying uninitialized data across a trust boundary; emits CWE-200, reports uninitialized byte/bit ranges, record field/padding details, and stack zero-init fix-it hints.

## Null-Terminated String and Byte Scanning

The string checking path starts from format/null-terminated-string attributes or call-details helpers:

- `check_for_null_terminated_string_arg` decorates diagnostics with a custom event and note, dereferences the argument, and calls `scan_for_null_terminator`.
- `scan_for_null_terminator_1` handles concrete region offsets, direct string constants, concrete store fragments in byte order, symbolic bindings, poison checks during simulated byte reads, and unknown/unterminated outcomes.
- `string_cst_has_null_terminator` and `svalue_byte_range_has_null_terminator` reason about string constants, one-byte integer constants, all-zero values, initial string regions, and `bits_within_svalue`.
- `iterable_cluster` is a local helper that snapshots concrete bindings and symbolic binding presence for byte-order traversal.

## Allocation and Dynamic Extents

`get_or_create_region_for_heap_alloc` chooses a reusable heap region not currently referenced or touched, records dynamic extents when size type is compatible, and can transition the state machine for a non-null allocation result. `create_region_for_alloca` creates a stack allocation region beneath the current frame and records its size. `set_dynamic_extents` performs taint and floating-point checks before recording size; `get_dynamic_extents` and `unset_dynamic_extents` read/remove it.

`check_region_size` protects casts from allocated buffers to incompatible pointer types. It skips non-casts, non-pointers, void/function pointees, unknown/one/zero-sized pointees, and struct/union inheritance or flexible-array patterns. It uses either constant capacity compatibility or `size_visitor`/`is_round_up` reasoning for symbolic capacity.

## Merging

`region_model::can_merge_with_p` requires identical current frame and exception stacks, merges stores through `store::can_merge_p` using `model_merger`, intersects dynamic extents only when matching regions have identical values, merges constraints with `constraint_manager::merge`, and purges constraints involving widening svalues that changed meaning.

`model_merger::mergeable_svalue_p` rejects merges of svalues with non-purgable state-machine state when external state is available, to avoid hiding resources such as malloc results by merging them with null/unknown values. `on_widening_reuse` records reused widening svalues that need constraint purging.

## Dependencies

This chunk depends heavily on GCC middle-end/tree APIs and analyzer components:

- GCC tree/GIMPLE APIs: `tree`, `gassign`, `gcall`, `greturn`, `tree_code`, `fold_build*`, `SSA_NAME_DEF_STMT`, `single_imm_use`, `DECL_*`, `TYPE_*`, `build*`, `layout_type`, `cgraph_node`, attributes, builtins, `internal_fn`, ranges, and pretty printers.
- Analyzer model APIs: `region`, `svalue`, `region_model_manager`, `store`, `store_manager`, `constraint_manager`, `reachable_regions`, `call_details`, `known_function`, `builtin_known_function`, `call_summary_replay`, state-machine/extrinsic state, program points/states, custom edges/events, pending diagnostics/notes, and uncertainty.
- Diagnostic/event APIs: `pending_diagnostic`, `diagnostic_emission_context`, `checker_path`, `checker_event`, SARIF properties, rich locations, CWE tags, event channels, and text-art dump widgets.
- GCC utility containers/macros: `auto_vec`, `hash_set`, bitmaps, `FOR_EACH_*`, `gcc_assert`, `gcc_checking_assert`, `DEBUG_FUNCTION`, `LOG_SCOPE`.

## Risks and Edge Cases

- The model depends on pointer identity and canonicalization for equality and merging; comparing non-canonical models can be misleading.
- Unknown calls deliberately over-approximate side effects, escaping reachable regions and purging mutable state/dynamic extents. This is conservative but can lose precision.
- `deref_rvalue` adds nonnull constraints by default; this suppresses false positives but can hide paths where dereference is UB or where nullness should remain explicit.
- Poison diagnostics are intentionally suppressed for optimized short-circuit transformations and deferred init assignments; these are targeted workarounds and may miss real issues in similar-looking code.
- String scanning is precise only for concrete byte fragments/string constants; symbolic bindings or symbolic offsets quickly degrade to unknown.
- Allocation-size diagnostics contain several structural exemptions for structs/unions and special patterns; false negatives are possible for inheritance/flexible-array-like layouts.
- `get_capacity` is approximate for some regions and may fall back to unknown or infer source base capacity as a copy bound.
- Floating-point constraints are mostly ignored, except allocation-size diagnostic detection.
- Return-by-reference handling relies on precomputing caller LHS before frame switch and on callee writes having occurred before pop.
- Dynamic extents are removed when a region may be null or mutably escaped; this avoids stale extents after realloc-like behavior but reduces later bound precision.

## Selftests in This Chunk

The selftest section starts at about line 7430. Covered tests and helpers include:

- Constant construction and `tree_cmp` sorting over unusual constants including NaNs and infinities.
- Dump assertions for `region_model` and text-art output.
- Compound type helper and `coord_test`.
- Struct field offsets and binding iteration order.
- Basic array element assignment.
- Representative-tree reconstruction for strings, array elements, and struct fields.
- Unique constant and unknown svalue interning.
- Initial, unary, binary, subvalue, bit-range, assignment, compound assignment, stack-frame, representative path-var, equality, and canonicalization tests.
- The beginning of state merge tests: empty model merges, contradictory global constraints, params/globals with shared placeholder values, constant/widening/unknown merge outcomes, and several pointer merge cases.

## Unresolved Cross-Chunk References

- The chunk ends at line 8832 in the middle of `test_state_merging`, after creating `placeholder_svalue placeholder_sval`. The remainder of this selftest, later constraint/allocation/memory-reference tests, and the final selftest registration function are in the next chunk.
- Many functions called here are declared or implemented in other files: `region-model.h`, `store.cc`, `region.cc`, `svalue.cc`, `constraint-manager.cc`, `region-model-reachability.cc`, known-function implementations, diagnostic factory helpers, taint/bounds helpers, and state-machine hooks.
- `on_asm_stmt`, bounds/taint helpers, allocation state-machine transition helpers, `impl_deallocation_call`, and several diagnostic factory functions are referenced but not defined in this chunk.
- `store::can_merge_p`, `store::on_unknown_fncall`, `constraint_manager::merge`, `reachable_regions`, and call-summary conversion semantics are essential to behavior but only invoked here.
- Exception unwinding after `exception_thrown_from_unrecognized_call::create_enode` delegates to `exploded_graph::unwind_from_exception`, outside this chunk.


### chunk_22598ad927af_0002 lines 8833-9564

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

