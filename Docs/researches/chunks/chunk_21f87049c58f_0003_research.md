# Chunk Research: chunk_21f87049c58f_0003

Source path: `sources/gcc/gcc/cobol/genapi.cc`
Line range: 17650-17762

## Scope

This chunk is the tail of `parser_symbol_add(struct cbl_field_t *new_var)`. It starts inside the no-ancestor data-allocation path after earlier code has computed `bytes_to_allocate`, handled special cases such as literals and external records, created `new_var_decl`, set `new_var->var_decl_node`, and possibly prepared `level_88_string`, `class_string`, `new_initial`, and `length_of_initial_string`.

The visible code finishes deciding whether and how to allocate backing storage for the COBOL field, creates the static/runtime field descriptor, frees temporary initial-value buffers, optionally emits initialization code, validates that the field type was not mutated unexpectedly, marks the field initialized, and returns.

## APIs

- `parser_symbol_add(cbl_field_t *new_var)` is the containing API. In this chunk it mutates `new_var->data_decl_node`, `new_var->attr`, and relies on `new_var->var_decl_node` and `new_var_decl` being prepared earlier.
- `gg_define_variable(type, name, scope)` is used to create GCC GENERIC variables for field backing storage.
- `build_array_type_nelts(UCHAR, bytes_to_allocate)` creates the byte-array type for external field storage.
- `data_decl_type_for(new_var)` selects a more specific scalar or array type for non-external storage.
- `gg_pointer_to_array(new_var->data_decl_node)` converts an array declaration into a usable data pointer.
- `gg_get_address_of(new_var->data_decl_node)` returns the address for scalar storage declarations.
- `actually_create_the_static_field(new_var, data_area, length_of_initial_string, new_initial, immediate_parent, new_var_decl)` initializes the runtime `cblc_field_type_node` descriptor.
- `initialize_variable_internal(new_var, explicitly=false, just_once=true)` emits default initialization for non-linkage, non-based, non-`FldLiteralN` variables.
- `free(level_88_string)` and `free(class_string)` release temporary strings allocated in earlier code paths.

## Control Flow

The chunk begins after an earlier branch has decided that `bytes_to_allocate` should be zero for some fields, notably `based_e`, `linkage_e`, and `local_e` cases. From there:

1. If the field is an `intermediate_e` `FldAlphanumeric`, no compile-time backing storage is allocated and `data_area` remains `null_pointer_node`; comments state runtime library allocation happens when a value is assigned.
2. Otherwise, if `bytes_to_allocate` is nonzero, the code builds a unique data symbol name in `achDataName`.
3. External fields use `new_var->name` directly as the data symbol, define an external `UCHAR` array, and use a pointer to that array as `data_area`.
4. Non-external fields preserve an existing leading underscore or prepend one, append `_data_<counter>`, choose stack storage for `intermediate_e` fields and static storage otherwise, define the storage using `data_decl_type_for`, and derive `data_area` from either array decay or scalar address.
5. If neither `level_88_string` nor `class_string` was prepared earlier, `new_initial` falls back to `new_var->data.initial` and `length_of_initial_string` to `new_var->data.capacity()`.
6. The `actual_allocate:` label is reached normally from this chunk or by a `goto` in an earlier external-record path. It calls `actually_create_the_static_field`.
7. Temporary level-88 and class strings are freed.
8. The generated field is initialized unless it is linkage, based, or `FldLiteralN`.
9. The function checks that `new_var->type` still equals the saved `incoming_type`, calls `gcc_unreachable()` on mismatch, sets `initialized_e`, and returns via the `done:` label.
10. If the outer earlier `if (!(new_var->attr & initialized_e))` was false, this tail prints `parser_symbol_add() skipping <name>` and returns without changing initialization state.

## State And Invariants

- `data_area` is a GCC `tree` pointer passed into the runtime field descriptor. It may be `null_pointer_node` for deferred or zero-sized storage cases.
- `new_var->data_decl_node` is assigned only when storage is actually defined or inherited earlier. Intermediate alphanumeric fields deliberately avoid storage assignment in this visible branch.
- `sv_data_name_counter` is a file-scope counter used to make generated backing storage names unique for non-external fields.
- External data names are predictable and not counter-suffixed. Non-external generated names are counter-suffixed and avoid a doubled leading underscore when `new_var->name` already starts with `_`.
- Storage scope is selected from field attributes: `external_e` maps to `vs_external`, non-external `intermediate_e` maps to `vs_stack`, and other non-external storage maps to `vs_static`.
- `actually_create_the_static_field` receives `length_of_initial_string` and `new_initial` after all level-88, class, and default-initial-value resolution has completed.
- `initialize_variable_internal` is called with `just_once=true`, so this path expects generated initialization to be idempotent for fields that are initialized as part of symbol creation.
- `initialized_e` is set only after field descriptor creation, optional initialization, and the type-stability check.

## Dependencies

- Earlier lines in `parser_symbol_add` establish `bytes_to_allocate`, `incoming_type`, `immediate_parent`, `new_var_decl`, `level_88_string`, `class_string`, and initial-value length state.
- Earlier paths may jump directly to `actual_allocate`, so the label in this chunk is part of a cross-range control-flow target.
- `data_decl_type_for` determines whether non-external data is represented as a scalar or an array, which controls whether this chunk uses `gg_get_address_of` or `gg_pointer_to_array`.
- GCC tree helpers and predefined tree/type nodes are required: `tree`, `UCHAR`, `ARRAY_TYPE`, `TREE_CODE`, `null_pointer_node`, and the `vs_*` storage-scope enum values.
- Runtime field construction depends on `actually_create_the_static_field` preserving the layout expected by generated COBOL runtime support.
- Initialization behavior depends on `initialize_variable_internal`, which has its own skips for register fields and intermediate alphanumeric fields.
- Attribute and type constants such as `intermediate_e`, `external_e`, `linkage_e`, `based_e`, `initialized_e`, `FldAlphanumeric`, and `FldLiteralN` define the branch semantics.

## Risks

- `sprintf` writes generated names into fixed `char achDataName[256]`; unusually long COBOL names could overflow unless `cbl_name_t` or upstream validation guarantees shorter names.
- External fields use the COBOL name directly for the data symbol, so duplicate external names or names needing C/GCC mangling must be handled before this point.
- Intermediate alphanumeric fields intentionally get a null data pointer here. Any later code that assumes `data_decl_node` or `data_area` is non-null for all initialized fields must account for this exception.
- The `actual_allocate` label is a `goto` target from earlier code, making local reasoning about allocation incomplete without the previous chunk.
- `new_initial` falls back to `new_var->data.initial` even when that pointer is null; `actually_create_the_static_field` must continue guarding length and `has_initial_value()` correctly.
- `free(level_88_string)` happens after `actually_create_the_static_field`; this is safe only because the helper builds its own string literal rather than storing the temporary pointer.
- Type mutation during descriptor creation or initialization is treated as fatal via `gcc_unreachable()`, so helpers must not normalize `new_var->type` as a side effect.
- The outer skip path only prints to `stderr`; repeated calls on an already initialized field silently avoid refreshing storage or descriptor state.

## Unresolved Cross-Chunk References

- The start of `parser_symbol_add`, including validation, parent/ancestor discovery, literal handling, and `bytes_to_allocate` setup, is outside this chunk.
- The branch that sets `bytes_to_allocate = 0` begins before line 17650, so the full set of zero-allocation attributes is inferred from immediate preceding context and should be verified in the adjacent chunk.
- The external-record path that jumps to `actual_allocate` is outside this line range.
- Definitions for `cbl_field_t`, field attributes, field type enums, GCC tree helper wrappers, and storage-scope enums are outside this chunk.
- The full behavior of `actually_create_the_static_field`, `data_decl_type_for`, and `initialize_variable_internal` is only referenced here and must be researched in their own chunks for complete per-file analysis.
