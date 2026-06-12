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
