# Research: sources/gcc/gcc/cobol/genapi.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_393b4e8ab1c1_0001: lines 1-9238
- chunk_eebc9b56c7c9_0002: lines 9239-17649
- chunk_21f87049c58f_0003: lines 17650-17762

## Synthesized Findings

### chunk_393b4e8ab1c1_0001 lines 1-9238

# Chunk Research: chunk_393b4e8ab1c1_0001

Source path: `sources/gcc/gcc/cobol/genapi.cc`
Line range: 1-9238

## Scope

This chunk is the opening 9,238 lines of `genapi.cc`, the COBOL front-end code generator bridge that turns parser events into GCC `tree`/GENERIC/GIMPLE-building calls and calls into the `libgcobol` runtime. The range covers file setup, program/function entry and exit generation, statement begin/end hooks, procedure labels, GO TO/PERFORM control flow, initialization tables, literal numeric conversion, ACCEPT/DISPLAY/EXHIBIT, assignment and MOVE dispatch to `move_helper`, ALLOCATE/FREE, XML PARSE scaffolding, arithmetic exception phrase labels, PROCEDURE DIVISION USING setup, logical/relational condition generation, and most inline/out-of-line PERFORM UNTIL/VARYING generation.

The chunk ends inside `parser_perform_inline_times`; only the prologue through `gcc_assert(tgt)` is visible. The body and completion of that API are cross-chunk.

## APIs And Entry Points

Visible externally callable parser/codegen entry points include:

- File/module/program lifecycle: `parser_enter_file`, `parser_leave_file`, `parser_enter_program`, `parser_end_program`, `parser_first_statement`, `parser_division`, `register_main_switch`, `use_static_call(bool)`.
- Statement lifecycle and exception environment: `parser_statement_begin`, `parser_statement_end`, `parser_compile_ecs`, `parser_compile_dcls`.
- Program calls and cancellation setup: `parser_call_target_update`, `parser_call_target_convention`, `parser_call_targets_dump`, `parser_initialize_programs`.
- Procedure and branch generation: `parser_enter_section`, `parser_enter_paragraph`, `parser_exit_section`, `parser_exit_paragraph`, `parser_exit_perform`, `parser_alter`, `parser_goto`, `parser_label_label`, `parser_label_goto`.
- PERFORM variants: `parser_perform_times`, `parser_perform(cbl_label_t*, bool)`, `parser_perform(const cbl_perform_tgt_t*, cbl_refer_t)`, `parser_perform_start`, `parser_perform_conditional`, `parser_perform_conditional_end`, `parser_perform_until`, and the incomplete `parser_perform_inline_times`.
- Data initialization and declaration helpers: `parser_initialize`, `parser_init_list_size`, `parser_init_list_element`, `parser_init_list`, `parser_initialize_table`.
- Input/output and environment statements: `parser_accept`, `parser_accept_exception`, `parser_accept_exception_end`, `parser_accept_command_line`, `parser_accept_command_line_count`, `parser_accept_envar`, `parser_set_envar`, date/time ACCEPT helpers, `parser_display_literal`, `parser_display_internal`, `parser_display_field`, `parser_display`, `parser_exhibit`, `parser_sleep`.
- Assignment/move and program termination: `parser_assign`, `parser_move` overloads, `parser_exit_program`, `parser_exit`, `parser_see_stop_run`.
- Allocation/XML/conditionals: `parser_allocate`, `parser_free`, `parser_xml_parse`, XML exception branch helpers, `parser_arith_error`, `parser_arith_error_end`, `parser_logop`, `parser_relop`, `parser_relop_long`, `parser_if`, `parser_else`, `parser_fi`, `parser_setop`, `parser_classify`.

Important internal helpers in this chunk include `treeplet_fill_source`, `trace1_init`, `build_main_that_calls_something`, `function_pointer_from_name`, `array_of_long_long`, `initialize_variable_internal`, `tree_type_from_field_type`, `find_procedure`, `build_dispatch_switch`, `build_alter_switch`, `build_entry_switch`, `dirty_to_binary`, `data_decl_type_for`, `program_end_stuff`, `walk_initialization`, `initialize_the_data`, `establish_using`, and the PERFORM lowering helpers.

## Control Flow

The lifecycle starts in `parser_enter_file`, which pushes the filename, creates the GCC translation unit and type nodes at top-level, and declares external `libgcobol` globals used throughout generated code. `register_main_switch`, `main_strings`, `next_program_is_main`, and `main_entry_point` coordinate optional synthesized `main()` generation. `parser_enter_program` mangles COBOL names, accounts for nested programs by appending parent symbol indexes, initializes function-level state through `enter_program_common`, and detects explicit `main` conflicts. `parser_leave_file` emits the `_perform_line_pairs` static table and, if requested, builds a trailing C `main()` that stashes `argc/argv`, pushes module-name state, marks `__gg__main_called`, and calls the selected COBOL function.

`parser_division` is the major phase gate. On DATA DIVISION it runs one-time runtime/codegen initialization through `initialize_the_data`. On PROCEDURE DIVISION it records the program symbol index, creates accessible-program side tables, emits global one-time initialization, handles CANCEL reinitialization by performing the initializer section, installs RETURNING storage/type, sets RETURN-CODE access, pushes module-name state, handles generated-main call bookkeeping, redirects ENTRY re-entry through `entry_switch_goto`, bookmarks the pseudo-return stack, and calls `establish_using` to chain formal arguments and bind LINKAGE data pointers.

Statement begin/end code is deliberately selective. `parser_statement_begin` records PERFORM line-pair data for debugger NEXT behavior, decides whether exception overhead is needed from enabled ECs or known file operation names, stores exception location fields, and calls `__gg__set_exception_environment`. `parser_statement_end` frees temporary fields passed in a list and nulls their data/allocated members.

Procedure control flow uses synthetic labels and pseudo-return stacks. `find_procedure` creates `cbl_proc_t` label/goto pairs for procedure top, exit, bottom, dispatch switch, ALTER switch, and no-alter continuation. Section/paragraph entry closes prior scopes, emits assembler-visible labels for GDB, appends ALTER-switch probes, and records current scope. Leaving a procedure appends its exit label, checks whether the global pseudo-return address matches the procedure, dispatches through the procedure-specific switch if needed, then appends the bottom label.

GO TO is either a direct jump to one procedure top or a generated `SWITCH_EXPR` on a DEPENDING value. PERFORM through a label range pushes a pseudo-return address for the terminal procedure, jumps to the start procedure, then appends the generated return label. At program end, `build_perform_dispatcher` emits a skipped "island" containing per-procedure pseudo-return switches, ALTER switches, and the ENTRY switch.

Inline and out-of-line PERFORM UNTIL/VARYING forms are lowered into explicit label/goto structures. The code distinguishes out-of-line targets from inline loops via `tgt->from()->type != LblLoop`. Test-before/test-after and varying/non-varying variants share `cbl_perform_tgt_t::addresses` for top, setup, test, testA, exit, conditional over/into/back labels. Conditional expressions are generated in parser-provided side blocks and re-entered through `condinto`/`condback` jumps.

Input/output paths mostly marshal COBOL descriptors, offsets, sizes, and special-name enums into `libgcobol` calls. ACCEPT chooses runtime calls for stdin, argument count/value, environment name/value, command line, environment variables, and date/time registers. DISPLAY selects stdout/stderr/device descriptors or special ARG/ENV side effects, writes literals directly when possible, and delegates field formatting to `__gg__display_clean`/`__gg__display`. EXHIBIT recursively prints variable names, subscripts, and refmods before values.

Assignments route through arithmetic/error labels and `move_helper`. `parser_assign` respects ON ERROR by preserving targets on compute/move errors, sets compute exception state through `__gg__process_compute_error`, and jumps into ON ERROR/NOT ERROR phrase islands. Plain `parser_move` prepares figurative constants as ALL when appropriate and forwards a `TREEPLET` source descriptor to `move_helper`.

Program termination flushes the pseudo-return stack and returns either an explicit RETURNING/status value, a copied alphanumeric/group result, or RETURN-CODE. `parser_exit` treats EXIT PROGRAM specially when the function was reached through generated `main()`, so top-level EXIT PROGRAM can behave like CONTINUE while recursive or called contexts return.

## State

Global and file-static state in this chunk is substantial:

- Debug/trace/show state: `bSHOW_PARSE`, `show_parse_sol`, `show_parse_indent`, `f_trace_debug`, `gv_trace_switch`, `bTRACE1`, `trace_handle`, `trace_indent`, `cursor_at_sol`, and optional hijacking state under `ENABLE_HIJACKING`.
- Main/module state: `main_strings`, `this_module_has_main`, `next_program_is_main`, `main_entry_point`, `suppress_cobol_entry_point`, and `ach_cobol_entry_point`.
- PERFORM/debug state: `perform_is_armed`, `perform_line_pairs`, and per-procedure pseudo-return/ALTER vectors stored in `cbl_proc_t`.
- File nesting and data initialization state: `file_level`, `initialized_data`, `vti_array`, `vti_constructor`, `vti_list_size`, and `vti_next_variable`.
- Call target state: `call_targets` maps caller/name pairs to call expressions needing forward-reference patching, while `called_targets` maps function declarations to call conventions.
- Runtime external variables are declared once in `parser_enter_file`, including exception fields, compute/rdigits fields, pseudo-return exit address, call-parameter side-channel fields, nop/main/entry fields, and unique program id.

Generated state is commonly stored in GCC `tree` nodes: static arrays for EC/DCL tables, initialization variable lists, PERFORM line pairs, custom alphabet tables, and program accessibility lists; local temporaries for condition results, counters, return values, file descriptors, error flags, and USING argument conversion.

COBOL symbol-table objects are mutated in several places. Numeric literals get capacity/digits/rdigits/attrs and `data_decl_node` set by `psa_FldLiteralN`. Initialization marks fields with `has_value_e`. LINKAGE/USING setup changes field `data`, `capacity` for ANY LENGTH, and child `data_decl_node`/offset-derived `data` pointers. ALLOCATE/FREE updates based-storage data pointers for a whole record subtree.

## Dependencies

The chunk is tightly coupled to GCC front-end internals (`tree`, `TREE_*`, `build_*`, `CONSTRUCTOR_APPEND_ELT`, `LABEL_DECL`, `SWITCH_EXPR`, `DECL_ARGUMENTS`) and to local codegen helpers from `gengen.h`, `genutil.h`, `genmath.h`, `compare.h`, `symbols.h`, and related COBOL front-end headers. Macros such as `IF`, `ELSE`, `ENDIF`, `WHILE`, `WEND`, `TRACE1`, `SHOW_PARSE`, `CHECK_FIELD`, and `CHECK_LABEL` hide much of the generated-tree construction.

Runtime dependencies are almost all `libgcobol` entry points and globals. Visible calls include `__gg__accept`, `__gg__get_argc`, `__gg__get_argv`, `__gg__get_command_line`, `__gg__accept_envar`, `__gg__set_envar`, date/time getters, `__gg__display`, `__gg__display_clean`, `__gg__set_arg_num`, `__gg__set_env_name`, `__gg__set_env_value`, alphabet/currency/program-state setup, `__gg__initialize_variable*`, `__gg__variables_to_init`, `__gg__mirror_range`, `__gg__allocate`, `__gg__deallocate`, XML parsing, pseudo-return stack functions, module-name functions, exception functions, call/cancel lookup functions, and USING/by-value conversion helpers.

Semantic dependencies include the COBOL symbol table (`symbol_at`, `current_program_index`, `cbl_field_of`, `cbl_label_of`, `parent_of`, `symbol_redefines`), field metadata (`cbl_field_t`, `cbl_refer_t`, `cbl_ffi_arg_t`, `cbl_perform_tgt_t`, `cbl_perform_vary_t`), source location functions (`cobol_location`, `current_token_location`, `CURRENT_LINE_NUMBER`, `current_filename`), character encoding/conversion state, and arithmetic helpers such as `get_binary_value`, `parser_add`, `refer_offset`, `refer_size_source`, and `refer_size_dest`.

Several functions rely on definitions outside this chunk: the declared `move_helper` body appears later in the file, `parser_local_add` and `parser_symbol_add` are later, call generation is later, and file I/O statement bodies are after this chunk.

## Risks And Edge Cases

The code uses a large amount of global/static mutable state, making ordering critical. `parser_enter_file` must run before APIs that reference external runtime variables; PROCEDURE DIVISION setup must happen before generated statement code assumes current function metadata; `parser_end_program` must build dispatcher islands after all procedure vectors are populated.

`program_reference_t` allocates `called` with `xstrdup` but has no destructor in this visible range. The map is long-lived for compilation, but repeated or large compilations may accumulate memory. Its `operator<` uses `0 < strcasecmp(...)`, which is the reverse of the usual less-than comparison and is worth checking against map lookup behavior.

The range has several static temporary variables inside codegen functions (`..pa_erf`, `..pac_erf`, `..pae_erf`, `..pit_v1`, `..pit_v2`). They are file-static in generated code, so reentrancy/recursion or nested generated paths must not assume independent temporaries unless protected by surrounding control flow.

Custom class-condition and level-88 encoding uses fixed or manually grown buffers. `get_class_condition_string` writes into an 8192-byte stack buffer and only checks remaining space for numeric domains, not all character-domain output. `level_88_helper` allocates `parent_capacity + 64`, which assumes the length-prefix formatting and figurative encodings cannot exceed that margin.

PERFORM lowering has many hand-built label graphs. Off-by-one or missing label creation can produce invalid CFGs or bad debugger stepping. The `MAX_AFTERS` fixed arrays in varying helpers are used with runtime `N` arguments; visible code does not guard every helper against `N > MAX_AFTERS`. Conditional count has a `MAXIMUM_UNTILS` check in `parser_perform_conditional`, but varying depth should be checked by callers or another chunk.

The unsigned reverse loop idiom `for(size_t i=N-1; i<N; i--)` depends on wraparound to terminate and is unsafe if `N == 0`. The visible callers appear to use PERFORM forms with at least one varying/until item, but that precondition is not enforced locally in all helpers.

`parser_display` asserts `!not_error` and `!error`, so DISPLAY exception phrases are not implemented in this path despite parameters existing. ACCEPT and arithmetic exception labels use "lacuna" code islands with gotos over the phrase body; incorrect pairing of begin/end APIs can leave unreachable or fall-through code.

`parser_exit` has special generated-main handling that can make EXIT PROGRAM a no-op for the top-level main-called invocation. This is intentional, but it means RETURN/GOBACK/EXIT PROGRAM behavior depends on `called_by_main_counter` side effects and `var_decl_main_called` being maintained correctly.

LINKAGE/USING setup mutates field descriptors at runtime, including child offsets and ANY LENGTH capacity. Optional arguments are represented by null data pointers when parameter count is short. Any downstream code that dereferences LINKAGE data without checking optional presence can crash generated programs.

`dirty_to_binary` manually parses numeric literal text into 128-bit integers and metadata. It handles signs, decimal points, and exponents, but it is sensitive to locale decimal-point state and assumes the incoming string is already syntactically valid.

The line range ends before `parser_perform_inline_times` completes, so any assessment of inline `TIMES` loop correctness is incomplete in this chunk.

## Unresolved Cross-Chunk References

The declaration of `move_helper` is visible near the top and many APIs call it, but its implementation is after this chunk. The exact MOVE conversion matrix, size-error semantics, and restore-on-error behavior must be resolved in a later chunk.

`parser_perform_inline_times` starts at line 9219 but its body is not visible before line 9238. The next chunk must document how inline `PERFORM ... TIMES` completes the label graph and counter handling.

Arithmetic helpers such as `parser_add`, numeric conversion internals such as `get_binary_value`, and many field creation APIs such as `parser_local_add`/`parser_symbol_add` are referenced or required here but implemented later or in other files.

File I/O statement generation (`parser_file_*`) starts after this chunk. `parser_statement_begin` already recognizes file operation names and stores exception environment for them, but the actual I/O exception raising and file-status handling are outside this range.

Call generation is only partly covered. This chunk records/updates literal call targets and resolves function pointers for initialization/cancel flows, but the main `parser_call`, ENTRY activation details beyond use in XML callbacks, and call-parameter side-channel producer logic are later.

The optional `ENABLE_HIJACKING` development path declares and references `hijack_for_development`/`hijacker`; their definitions are outside this line range.


### chunk_eebc9b56c7c9_0002 lines 9239-17649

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


### chunk_21f87049c58f_0003 lines 17650-17762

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

