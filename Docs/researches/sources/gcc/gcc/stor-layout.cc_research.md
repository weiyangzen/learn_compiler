# Research: sources/gcc/gcc/stor-layout.cc

## Purpose
`stor-layout.cc` is GCC's core storage-layout engine for tree types and declarations. It computes size, alignment, mode, bit positions, and helper metadata for scalar types, arrays, records, unions, bit-fields, and declarations, while also handling difficult cases such as variable-sized objects and self-referential size expressions.

## Important APIs/Data Structures
- `layout_type(tree)` is the main dispatcher. It switches on `TREE_CODE` and fills `TYPE_SIZE`, `TYPE_SIZE_UNIT`, `TYPE_ALIGN`, and `TYPE_MODE`.
- `layout_decl(tree, unsigned)` computes `DECL_SIZE`, `DECL_SIZE_UNIT`, `DECL_ALIGN`, and `DECL_MODE` for `VAR_DECL`, `PARM_DECL`, `RESULT_DECL`, `TYPE_DECL`, and `FIELD_DECL`.
- `record_layout_info` is the state carrier for aggregate layout. `start_record_layout`, `place_field`, `normalize_rli`, `rli_size_so_far`, and `finish_record_layout` manipulate it.
- `variable_size`, `self_referential_size`, and `finalize_size_functions` form the deferred-evaluation path for nonconstant and self-referential sizes.
- Mode helpers such as `mode_for_size_tree`, `bitwise_type_for_mode`, `bitwise_mode_for_size`, `compute_record_mode`, and `compute_array_mode` map logical sizes to target modes.
- Type constructors `make_signed_type`, `make_unsigned_type`, `make_fract_type`, `make_accum_type`, `initialize_sizetypes`, `fixup_signed_type`, and `fixup_unsigned_type` bootstrap canonical integer and fixed-point types.

## Control Flow
- Variable-size paths start in `variable_size`. Constant trees return immediately, placeholder-containing trees go through `self_referential_size`, global bindings are left untouched, and ordinary local expressions become `SAVE_EXPR`s.
- Self-referential sizes are copied with placeholder-sensitive walking, converted into helper functions with artificial parameters, queued in `size_functions`, and later lowered in `finalize_size_functions` via `allocate_struct_function`, `gimplify_function_tree`, and `cgraph_node::finalize_function`.
- `layout_decl` begins from the type-derived defaults, then specializes field layout for packing, bit-fields, target ABI rules, explicit user alignment, warning generation, and dynamic-size canonicalization.
- Record/union layout runs `start_record_layout` once, `place_field` for each field, `finalize_record_size` to compute final size and padding, `compute_record_mode` to choose a register mode when safe, `finalize_type_size` for final rounding and variant propagation, and `finish_bitfield_layout` to build bit-field representatives for later accesses.
- `layout_type` dispatches by kind. Scalars get sizes from precision/mode, arrays derive extent from index bounds, records/unions iterate their fields through `record_layout_info`, and aggregates finish with `finalize_type_size`.

## Dependencies
- Heavy tree infrastructure: `tree.h`, `tree-inline.h`, `fold-const.h`, `gimplify.h`, and declaration/type macros.
- Target- and ABI-dependent hooks from `target.h`, `tm_p.h`, `calls.h`, and many layout macros such as `ROUND_TYPE_ALIGN`, `BIGGEST_FIELD_ALIGNMENT`, `ADJUST_FIELD_ALIGN`, and `STRUCTURE_SIZE_BOUNDARY`.
- Frontend hooks via `langhooks.h` for binding-level checks and padding-sensitive size queries.
- Identifier construction through `stringpool.h` for generated helper function names and builtin type names.
- RTL/debug/cgraph pieces via `emit-rtl.h`, `varasm.h`, `debug.h`, `dumpfile.h`, and `cgraph.h` for size helper emission and diagnostics.

## Integration Points
- Frontends and generic tree-building code call `layout_type` and `layout_decl` whenever types or decls become complete.
- Record layout feeds later lowering stages through `DECL_FIELD_OFFSET`, `DECL_FIELD_BIT_OFFSET`, `DECL_MODE`, `TYPE_MODE`, and bit-field representatives.
- Deferred size helper functions integrate with the normal function pipeline, including debug hooks and call graph finalization.
- Warning paths connect directly to user diagnostics for `-Wpadded`, `-Wpacked`, `-Wlarger-than`, and alignment-related messages.

## Risks
- Self-referential size handling is fragile: placeholder misuse, unexpected `SAVE_EXPR`s, or frontend-global contexts can leave trees in forms later passes do not expect.
- ABI behavior depends on many target hooks and macros, especially for packed fields, PCC compatibility, MS bit-field layout, vector support, and strict alignment.
- Variable-size aggregates and nonconstant offsets can easily degrade into conservative alignment decisions or create hard-to-debug mislayout if invariants are violated.
- Bit-field representative generation has correctness constraints around overlapping regions and nonconstant offsets; when those fail, the code intentionally falls back to less optimal representations.

## Test/Build Signals
- The file ends by including generated GC support (`gt-stor-layout.h`), which signals tight integration with GCC's gengtype/GC build pipeline.
- Numerous `gcc_assert`, `gcc_checking_assert`, `warning`, and `error` paths act as internal correctness and ABI regression signals during bootstrap and testsuite runs.
- The code emits dump/debug information (`dump_function`, `debug_rli`) and uses target hooks extensively, so cross-target bootstrap/tests are the main validation channel rather than standalone unit tests.
