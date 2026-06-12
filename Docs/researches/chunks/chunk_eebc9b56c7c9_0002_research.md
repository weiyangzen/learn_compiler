# Chunk Research: chunk_eebc9b56c7c9_0002

Source: `sources/gcc/gcc/cobol/genapi.cc`
Line range: 9239-17649

## Scope Summary

This chunk is a large middle section of `genapi.cc` that emits GCC trees for COBOL runtime behavior. It starts in the tail of inline `PERFORM ... TIMES` generation, then covers conditional level-88 setting, file connector and file I/O statements, `INSPECT`, intrinsic functions, linear and binary `SEARCH`, table/file `SORT` and `MERGE`, `STRING` and `UNSTRING`, dynamic and static `CALL`, `ENTRY`, bit and pointer operations, nested-program call hierarchy tables, exception helpers, fast move helpers, debug print helpers, static field construction helpers, local variable setup, attribute mutation, and the beginning of `parser_symbol_add`.

The implementation pattern throughout is parser-facing API functions that validate parser inputs, emit tracing/debug output through `SHOW_PARSE` and `TRACE1`, create or reuse temporary GCC `tree` variables, and call libgcobol runtime entry points named `__gg__...` through helpers such as `gg_call`, `gg_call_expr`, `gg_assign`, `IF`, `ELSE`, `ENDIF`, `WHILE`, and `WEND`.

## APIs and Responsibilities

### PERFORM and Condition Names

The visible opening lines finish `parser_perform_inline_times`. They append test labels, decrement a stack-local counter, branch back to the inline `PERFORM` top while the counter is positive, and otherwise branch to the exit label. The setup label fetches the count from `how_many` with `get_binary_value`, validates it is greater than zero, and falls through to the exit label when not.

`parser_set_conditional88(const cbl_refer_t&, bool)` sets a level-88 condition by writing a true-domain or false-domain value into the parent field. Ordinary strings are converted from source encoding to parent encoding with `__gg__iconverter` and assigned through `__gg__refer_from_string`; figurative constants are sent to `__gg__parser_set_conditional`.

### File Connector and File I/O

`parser_file_add(cbl_file_t*)` creates the static or external runtime file connector structure for an FD/SD. It builds flattened arrays for key fields, key numbers, and uniqueness flags, validates/accesses record-size metadata, adjusts UTF stride for variable records, and calls `__gg__file_init`. It stores the resulting connector in `file->var_decl_node`.

`parser_file_open` has overloads for an array of files and a single file. The single-file form validates mode and connector state, resolves ASSIGN names either as a file-name field or an environment-variable name, marks `sv_is_i_o`, stores source location for exception reporting, calls `__gg__file_open`, and then syncs any user status field.

`parser_file_close`, `parser_file_read`, `parser_file_write`, `parser_file_delete`, `parser_file_rewrite`, and `parser_file_start` are direct emitters around runtime file operations. They enforce parser-side invariants such as non-null file connectors, access mode compatibility, `EXTEND` only for sequential access, and nonzero read key selector. They all update `sv_is_i_o`, call `store_location_stuff`, emit a runtime call, and generally call `set_user_status`.

`set_user_status(cbl_file_t*)` is a local helper that updates a user status field from the runtime file connector through `__gg__set_user_status`. It deliberately passes field and file addresses rather than cached memory addresses because linkage fields can move.

`parser_file_delete_file`, `parser_file_delete_on_exception`, `parser_file_delete_not_exception`, and `parser_file_delete_end` implement the file-system `DELETE FILE` statement, distinct from record deletion. `set_up_delete_file_label` lazily allocates label/goto pairs for exception, no-exception, bottom, and over routes. The main delete-file API loops over files, resolves file names like `OPEN`, calls `__gg__file_remove`, ORs return codes into a local error flag, and branches to the exception or no-exception label.

### INSPECT and Intrinsics

`inspect_tally` builds compact runtime arrays for `INSPECT ... TALLYING`. It counts required integer slots and `cbl_refer_t` referlets, reallocates static integer storage when needed, populates strict positional arrays, creates a referlet array via `build_array_of_referlets`, and chooses `__gg__inspect_format_1_sbc` for single-byte non-UTF-like encodings or `__gg__inspect_format_1` otherwise.

`inspect_replacing` is the parallel helper for `INSPECT ... REPLACING`. It asserts exactly one operation, counts identifier-3, identifier-4, identifier-5, and bound metadata, populates integer and referlet arrays, rejects `FldLiteralN` referlets, and calls `__gg__inspect_format_2`.

`parser_inspect` dispatches to tallying or replacing based on whether `operations[0].tally.field` exists. `parser_inspect_conv` emits format-4 conversion through `__gg__inspect_format_4`.

The intrinsic APIs are mostly thin wrappers:

`parser_intrinsic_find_string` calls `__gg__find_string`.
`parser_intrinsic_convert` calls `__gg__convert`.
`parser_module_name` calls `__gg__module_name`.
`parser_intrinsic_numval_c` selects `__gg__test_numval_c` or `__gg__numval_c` and rejects unsupported locale or anycase modes.
`parser_intrinsic_subst` builds control bytes and two referlet arrays for `__gg__substitute`.
`parser_intrinsic_callv` builds a runtime array of refs for variable-arity intrinsics.
`parser_intrinsic_call_0` through `parser_intrinsic_call_4` handle fixed-arity intrinsics, with special cases for `__gg__random`, `__gg__when_compiled`, `__gg__length`, and `__gg__char`.

The `__gg__length` special case computes length in logical characters by dividing byte size by encoding stride, accounting for tables, subscripts, `DEPENDING ON`, hex-encoded fields, and field classes that should not be stride-divided.

### SEARCH, SORT, MERGE, RETURN

`field_increment` reads a numeric/index field, adds one, and stores it back with `__gg__int128_to_field`.

Linear search state is allocated by `create_lsearch_address_pairs` and driven by `parser_lsearch_start`, `parser_lsearch_conditional`, `parser_lsearch_when`, and `parser_lsearch_end`. The generated control flow initializes a counter from `VARYING` or index, checks it against the table `DEPENDING ON` limit, routes to AT EXIT when exhausted, emits each WHEN conditional through `parser_if`, skips failed WHEN bodies by a fresh `jump_over` pair, increments counter/index/varying at loop bottom, and frees the temporary `cbl_lsearch_t`.

Binary search is handled by `parser_bsearch_start`, `parser_bsearch_conditional`, `parser_bsearch_when`, and `parser_bsearch_end`. It builds signed `left`, `right`, and `middle` variables, initializes `right` from table cardinality, computes middle, writes the OCCURS index field with `__gg__int128_to_field`, routes too-small and too-big comparisons back into the search loop, and falls into AT END when `left > right`. `is_ascending_key` walks the field ancestry and OCCURS key metadata to identify sort direction for a key.

`parser_sort` sorts an in-memory table. It flattens multi-field keys into arrays of field pointers and ascending flags, computes table size from `DEPENDING ON`, temporarily pushes alphabet state when requested, calls `__gg__sort_table`, and frees generated arrays.

`parser_file_sort` implements file SORT format 1 in three phases: open/write workfile and feed it from input procedure or USING files, reopen and sort the workfile through `__gg__sort_workfile`, then transfer sorted records to GIVING files or an output procedure. It reuses `parser_file_open`, `parser_file_close`, `parser_perform`, and the key-flattening logic from table sort.

`parser_release` writes a record to its sort workfile using `__gg__file_write`.

`parser_return_start`, `parser_return_atend`, `parser_return_notatend`, and `parser_return_finish` implement SORT/MERGE `RETURN`. They allocate per-workfile label state, read from the workfile, optionally move the SD record into the `INTO` target, branch to AT END or NOT AT END clauses based on file status, suppress EOF exceptions when AT END handles them, and free label state at finish.

`parser_file_merge` merges multiple input files into a workfile using flattened key metadata and an array of file pointers. It normalizes a line-sequential default workfile to sequential, opens workfile and inputs, optionally checks EC-SORT-MERGE-FILE-OPEN conditions, calls `__gg__merge_files`, closes inputs, then transfers the merged workfile to output files or an output procedure.

### STRING and UNSTRING

`parser_string_overflow` and `parser_string_overflow_end` allocate `cbl_unstring_t` label state used by both `STRING` and `UNSTRING` overflow and not-overflow clauses. They emit an over-goto to skip clause bodies and an into-label for clause execution.

`parser_unstring` builds delimiter referlets, output/delimiter/count referlets, an ALL flags string, and calls `__gg__unstring`. It then branches into ON OVERFLOW and NOT ON OVERFLOW clause bodies based on the returned flag and frees the clause label state.

`parser_string` builds an integer descriptor array containing source counts and a referlet array containing target, pointer, delimiter operands, and source operands. It calls `__gg__string`, routes overflow/not-overflow bodies, frees the integer descriptor, and frees overflow state.

### CALL, ENTRY, Bit Operations, Pointers

`parser_call_exception` and `parser_call_exception_end` allocate and route label state for CALL exception phrases.

`create_and_call` is the core CALL emitter. It converts COBOL `USING` arguments according to BY REFERENCE, BY CONTENT, and BY VALUE semantics; supports ADDRESS OF and LENGTH OF modifiers; handles omitted parameters; fills global call parameter count, lengths, and signature variables; builds either a call through a runtime function pointer or a direct function decl; records call targets for later fix-up; handles RETURNING conversion for `char *`, integer, and floating return types; assigns IBM dialect return values to RETURN-CODE when no explicit RETURNING target exists; frees BY CONTENT copies; and branches into NOT ON EXCEPTION when applicable.

`parser_call` resolves static literal calls, pointer calls, and dynamically named calls. Dynamic calls check for a null function pointer, raise EC-PROGRAM-NOT-FOUND on failure, route ON EXCEPTION when present, suppress declarative processing by clearing the exception code, or emit a warning when the exception is not enabled and no ON EXCEPTION phrase exists. It finalizes exception label state for both EXCEPTION and NOT EXCEPTION clauses.

`parser_entry_activate` only asserts the program index relationship in this chunk. `parser_entry` emits a separate C-level function for a COBOL `ENTRY`, establishes USING parameters, stores an entry index, calls the parent program, finalizes the entry function, and places the label that the parent program will jump to on re-entry.

`parser_bitop` emits SET/CLEAR/ON/OFF switch-bit behavior through `__gg__bitop`, assigning ON/OFF boolean results to a `FldConditional` target. `parser_bitwise_op` emits AND/OR/XOR value operations through `__gg__bitwise_op`.

`parser_set_pointers` implements pointer and ADDRESS OF assignment. It special-cases SET pointer TO ENTRY name by resolving a function pointer, otherwise calls `__gg__set_pointer`; ADDRESS OF targets must be linkage or based fields, and linkage offsets are propagated after changing a level-01 data pointer.

### Program Hierarchy and Exceptions

The local `hier_node` structure and helpers build nested-program visibility metadata. `parser_program_hierarchy` constructs a tree from `cbl_prog_hier_t`, computes each caller's directly callable children plus COMMON siblings/uncles while avoiding name shadowing, sorts each callable list by mangled name, creates static constructor tables of accessible names and function pointers, and writes them into translation-unit variables. It emits a small skipped island of code around the table-building statements and avoids duplicating callers through a static `callers` set.

`parser_set_numeric` stores a constant integer into a field through `__gg__int128_to_field`.

Exception helpers include `parser_exception_clear`, `parser_exception_raise`, `parser_match_exception`, `parser_check_fatal_exception`, `parser_push_exception`, `parser_pop_exception`, `parser_clear_exception`, `parser_exception_file`, and `parser_file_stash`. They interact with global exception state, enabled-exception configuration, `sv_is_i_o`, and runtime helpers such as `__gg__set_exception_code`, `__gg__match_exception`, `__gg__check_fatal_exception`, `__gg__exception_push`, `__gg__exception_pop`, `__gg__clear_exception`, `__gg__func_exception_file`, and `__gg__file_stash`.

### Move Helpers and Field Construction

The `ENABLE_HIJACKING` block contains development-only code paths for generating replacement test programs and injected code; these are guarded by the preprocessor.

`conditional_abs` makes a generated numeric source absolute when the destination field is not signable.

`get_reference_to_data` derives an lvalue or pointer-like tree for a field's backing data, handling scalar/array combinations, type-size differences, offsets, and REDEFINES-like casts.

`mh_identical` fast-paths byte-identical moves when both refs are super-clean and field type, capacity, digits, rdigits, sign-related attributes, and encoding match.

`mh_source_is_literalN` handles numeric-literal moves into alphanumeric/group, pointer/index, binary, display/binary/edited/packed, alpha-edited, and float destinations. It performs source-code-to-target encoding conversion for display text, sign stripping for numeric-to-alpha, little-endian storage for pointer/index, scaling, size-error checks, and direct float stores.

`float_type_of`, `mh_dest_is_float`, `picky_memset`, `picky_memcpy`, `mh_numeric_display`, `mh_little_endian`, `mh_source_is_group`, `mh_source_is_literalA`, `have_common_parent`, and `mh_alpha_to_alpha` implement progressively broader move fast paths before falling back to `__gg__move`.

`move_helper` orchestrates all move fast paths. It optionally preserves the destination in a reusable static stash for restore-on-error, clears and propagates size-error flags, toggles `refmod_e` around runtime moves involving refmods, sets `REFER_T_MOVE_ALL` and `REFER_T_ADDRESS_OF` flags, calls `__gg__move` for the default path, restores on computational error when requested, and raises EC-SIZE-TRUNCATION when requested without restore.

Debug helpers `parser_cast_long`, `parser_print_long`, and `parser_print_string` wrap tree casts and `gg_printf`. `real_powi10` computes a FLOAT128 power of ten.

`convert_data_initial`, `actually_create_the_static_field`, `psa_global`, `psa_new_var_decl`, and `psa_FldLiteralA` are helpers for static cblc field creation. They convert initial data with a terminator, build cblc field structure constructors, declare external global registers and data areas, choose VAR_DECL scope/name for external, intermediate, filler, empty-name, and regular fields, and create static literal alphanumeric fields.

`parser_local_add` registers local variables for cleanup, allocates stack storage for level 01/77 local data, and initializes the variable. `parser_field_attr_set` toggles a field's runtime attr bits.

`parser_symbol_add` begins static symbol creation. In the visible portion it logs field metadata, returns early for hijacking, validates level-01 OCCURS sizing, handles already-created conditional nodes, globals, literal alphanumerics, parent/redefines ancestry, invalid missing ancestors, conditional fields, numeric binary capacities, level-88 domain strings, null pictures, scaled numeric-edited picture normalization, class condition strings, external FD record-base naming, numeric-edited signability inference, zero-capacity validation, external record data allocation, ancestor-shared data allocation, numeric literal handling, and the start of top-level data allocation. The function continues beyond this chunk.

## Control Flow

Most APIs emit runtime control flow rather than executing COBOL semantics immediately. Generated branches use GCC tree macros and helpers such as `IF`, `ELSE`, `ENDIF`, `WHILE`, `WEND`, `gg_create_goto_pair`, and `gg_append_statement`.

File, sort, merge, string, unstring, call, search, and return statements all allocate small parser-side state structures containing go-to and label trees, then rely on the parser's later callbacks to place labels around clause bodies. This chunk frequently emits an initial "go over clause body" branch, later places an "into clause body" label, and finally places a bottom label after all clause bodies.

SEARCH and SEARCH ALL are the most explicit in emitted control flow: linear search loops through a counter and WHEN tests, while binary search maintains left/right/middle and routes comparisons through too-small and too-big labels. SORT and MERGE use multi-phase imperative flows with runtime status checks after open/sort/read/write operations.

CALL has two control-flow layers: runtime function resolution can branch to exception handling, and successful calls can branch to NOT ON EXCEPTION clause bodies. RETURN branches based on file status into AT END, NOT AT END, or bottom paths.

## State and Data Structures

Important persistent or shared state touched in this chunk includes:

`sv_is_i_o`, set by file and SUBSTITUTE-related operations and read by fatal-exception checking.
`file->var_decl_node`, created by `parser_file_add` and consumed by all file operations.
`file->addresses`, allocated for SORT/MERGE RETURN and freed in `parser_return_finish`.
`name->structs.delete_file`, `name->structs.unstring`, `name->structs.call_exception`, `name->structs.lsearch`, and `name->structs.bsearch`, allocated for statement clause routing and usually freed in the corresponding finish function.
Static scratch trees such as inspect integer arrays, file-write advance variables, float/move helper temporaries, and move stash buffers.
Global call ABI variables such as `var_decl_call_parameter_lengths`, `var_decl_call_parameter_count`, and `var_decl_call_parameter_signature`.
`current_function->entry_goto_expressions`, extended by `parser_entry`.
Program hierarchy static tables and a static `callers` set in `parser_program_hierarchy`.
Field metadata pointers `var_decl_node` and `data_decl_node`, progressively filled by `parser_symbol_add` and helpers.

Memory ownership is mixed. Parser-side temporary C arrays are often allocated with `xmalloc` and freed in the same function; generated runtime buffers are allocated with emitted `gg_malloc` and sometimes reused or freed by emitted code. Several statement label structs are allocated with `xmalloc` and freed after final label placement.

## Dependencies

This chunk depends heavily on GCC tree construction APIs and local wrappers: `gg_define_variable`, `gg_define_int`, `gg_define_size_t`, `gg_assign`, `gg_call`, `gg_call_expr`, `gg_malloc`, `gg_realloc`, `gg_free`, `gg_memcpy`, `gg_memmove`, `gg_memset`, `gg_array_value`, `gg_get_address_of`, `gg_pointer_to_array`, `member`, `build_int_cst_type`, and related type globals such as `SIZE_T`, `INT`, `LONG`, `INT128`, `UCHAR_P`, `CHAR_P`, and cblc runtime struct types.

It depends on symbol and field metadata helpers: `symbol_at`, `symbol_elem_of`, `symbol_field_forward`, `symbol_file_record`, `symbol_file_record_sizes`, `symbol_record_file`, `symbol_unique_index`, `cbl_field_of`, `parent_of`, `symbol_redefines`, `field_index`, `is_table`, `depending_on_value`, `refer_offset`, `refer_size_source`, `refer_size_dest`, `qualified_data_location`, `refer_is_clean`, `refer_is_super_clean`, and field-type predicates.

Runtime dependencies are primarily libgcobol entry points: file operations, inspect operations, intrinsic operations, sort/merge, string/unstring, CALL support, exception handling, move conversion, numeric conversion, floating conversion, pointer setting, and program state push/pop.

Encoding and collation behavior depends on `__gg__get_charmap`, `__gg__iconverter`, `current_encoding`, `DEFAULT_SOURCE_ENCODING`, `DEFAULT_32_ENCODING`, source/default encoding metadata on fields, and `parser_alphabet_use`.

Exception behavior depends on `cdf_enabled_exceptions`, `process_this_exception`, `set_exception_code`, `set_exception_code_func`, `parser_exception_raise`, and constants such as EC-PROGRAM-NOT-FOUND, EC-SIZE-TRUNCATION, EC-SORT-MERGE-FILE-OPEN, and file status thresholds like `FsEofSeq`, `FsKeySeq`, and `FhNotOkay`.

CALL generation depends on `function_pointer_from_name`, `tree_type_from_field_type`, `parser_call_target`, `parser_call_target_convention`, `current_call_convention`, `use_static_call`, `dialect_ibm`, `establish_using`, and `cobol_name_mangler`.

## Risks and Edge Cases

Several functions validate inputs only after dereferencing them in logging or error messages. For example, some file APIs reference `file->name` in diagnostics around paths where `file` may be null. This may be acceptable if parser contracts forbid nulls, but the code contains redundant null checks suggesting defensive intent.

`parser_file_read` and `parser_file_write` contain duplicated null and `var_decl_node` checks with mismatched diagnostic text referring to `field`. This is likely harmless generated-code behavior but increases maintenance risk.

`parser_file_add` contains explicit comments about parser/file codeset bugs and a UTF-16 variable-record-size hack that asserts if parser behavior changes. File record-size and encoding correctness are cross-component risks.

Many helpers use static scratch `tree` variables or static buffers. That matches generated-code style but can become incorrect if reentrancy, nested generated flows, or multiple concurrent translation contexts are introduced.

Several statement helpers allocate label structs and assume the parser will call the matching finish function. Missing or reordered callbacks would leak parser memory and may emit dangling goto/label state.

`inspect_tally` handles an empty match list in a `bound_characters_e` branch by incrementing `pcbl_index` without assigning referlets. That relies on default-constructed `cbl_refer_t` values and matching runtime interpretation.

CALL BY CONTENT `LENGTH OF` allocation appears to allocate based on `length` while passing a pointer-to-pointer style address into `__gg__copy_as_big_endian`; this may be intentional but is subtle and should be checked with the runtime ABI.

`parser_file_merge` mutates `workfile->org` from line sequential to sequential and updates the emitted runtime connector. That visible state mutation can affect later operations on the same file object.

`parser_program_hierarchy` uses a static `callers` set to avoid duplicate table construction across calls. This assumes caller ordinals remain globally unique and that regenerated hierarchy data for an existing caller should be ignored.

`have_common_parent` exists to decide `memmove` versus `memcpy`, but its comment references undefined behavior and reference modification subtleties. The function returns false for refmods, allowing faster `memcpy` even when overlapping refmod storage is undefined by COBOL; this is spec-aligned but can surprise tests expecting stable overlap behavior.

`mh_numeric_display` is complex, with many compile-time paths for sign, scale, digit counts, and encoding. It is optimized for single-byte same-encoding numeric display and bypasses the runtime move routine, making it a high-risk area for subtle sign or truncation bugs.

`parser_symbol_add` is cut off mid-allocation in this chunk, so conclusions about final initialization, constructor emission, and `done` handling are incomplete here.

## Unresolved Cross-Chunk References

The chunk starts after the beginning of `parser_perform_inline_times`; earlier setup of `tgt`, `how_many`, labels, and the inline body is outside this range.

Definitions for most tree helpers, parser macros, runtime type globals, symbol-table helpers, and exception helpers are outside this chunk.

`parser_move`, `parser_perform`, `parser_if`, `parser_alphabet_use`, `initialize_variable_internal`, `psa_FldLiteralN`, `get_level_88_domain`, `get_class_condition_string`, `remove_p_from_picture`, `tree_type_from_field_type`, `copy_little_endian_into_place`, `get_binary_value`, `get_binary_value_from_float`, `build_array_of_referlets`, `build_array_of_refers`, and `build_array_of_size_t` are referenced but defined elsewhere or earlier in the same file.

Runtime routines named `__gg__...` are not implemented in this chunk; their ABI expectations drive much of the array packing and flag behavior described above.

`parser_symbol_add` continues beyond line 17649. The remaining data declaration allocation, static field constructor call, initialization, label `done`, and cleanup behavior must be researched in the following chunk before producing a complete per-file account.
