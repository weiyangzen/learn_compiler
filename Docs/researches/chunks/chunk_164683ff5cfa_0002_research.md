# Chunk Research: chunk_164683ff5cfa_0002

Source path: `sources/gcc/gcc/cobol/parse.y`
Line range: 6942-14159

## Scope

This chunk covers the middle and tail of the COBOL parser grammar plus the first large block of C++ helper implementations after the Bison `%%` separator. The grammar portion spans expression/reference helpers, many Procedure Division statements, CDF declaratives, XML statements, intrinsic functions, and common optional-token rules. The C++ portion implements statement prolog/epilog behavior, token lookup, label/function repository handling, arithmetic/string/unstring helpers, data-section validation, `INITIALIZE` expansion, declarative header emission, literal/figurative-constant utilities, dialect/feature state, and literal refmod/subscript validation.

## APIs And Entry Points

- Grammar nonterminals for references and names:
  - `scalar`, `tableref`, `tableish`, `refmod`, `name`, `qname`, `ctx_name`, `context_word`, `typename`.
  - They construct `cbl_refer_t`, resolve qualified data names through `name_queue`, validate table dimensions and literal subscripts/refmods, and create forward data references outside Procedure Division.
- Statement grammar implemented in this chunk:
  - `move`, `multiply`, `subtract`, `open`, `close`, `perform`, `read`, `write`, `delete`, `rewrite`, `start`, `merge`, `set`, `search`, `sort`, `release`, `return_stmt`, `inspect`, `initialize`, `call`, `entry`, `cancel`, `alter`, `go_to`, `resume`, `string`, `unstring`, `raise`, `xmlgenerate`, and `xmlparse`.
  - Most statement bodies call `statement_begin()` before semantic emission and then hand normalized arguments to parser/AST APIs such as `parser_move2`, `ast_multiply`, `parser_file_read`, `parser_file_write`, `parser_perform_until`, `parser_sort`, `parser_file_sort`, `ast_inspect`, `initialize_statement`, `ast_call`, `stringify`, `unstringify`, `parser_xml_parse`, and related exception/declarative APIs.
- Error and exception clause APIs:
  - Arithmetic `SIZE ERROR` clauses use `parser_arith_error()`/`parser_arith_error_end()`.
  - I/O clauses share `io_invalids`/`io_invalid`, which flush pending file operation argument objects and wraps generated code in `parser_if()`/`parser_else()`/`parser_fi()`.
  - `ON EXCEPTION`, `NOT ON EXCEPTION`, `ON OVERFLOW`, `AT END`, and `AT EOP` clauses use label allocation plus specific parser end functions.
- Intrinsic and UDF APIs:
  - `intrinsic_call`, `function`, `function_udf`, `intrinsic`, `intrinsic0`, `intrinsic_I`, `intrinsic_N`, `intrinsic_X`, `intrinsic_v`, and related categories select return fields and call `intrinsic_call_0/1/2/3/4`, `parser_intrinsic_callv`, `parser_intrinsic_convert`, `parser_intrinsic_numval_c`, `parser_intrinsic_find_string`, `parser_intrinsic_subst`, `parser_module_name`, and `ast_call` for UDFs.
  - UDF calls validate against `current_t::udf_args_valid()` and create temporaries cloned from the declared returning field.
- C++ helper APIs defined after grammar end:
  - `ast_call()`, `statement_begin()`, `statement_prolog()`, `statement_epilog()`, `possible_ec()`.
  - `keyword_str()`, `keyword_tok()`, `current_tokens_t::tokenset_t::find()`.
  - `constant_index()`, `relop_of()`, `relop_invert()`, `classify_of()`, `rounded_of()`, `current_rounded_mode()`.
  - `label_add()`, `paragraph_reference()`, `perform_t::ec_labels_t::new_label()`.
  - `current_t::repository_add_all()`, `current_t::udf_update()`, `current_t::udf_args_valid()`, `current_t::repository_add()`, `current_t::repository_in()`, `repository_function_tok()`, `function_descr_t::init()`.
  - `ast_op()`, `ast_add()`, `ast_subtract()`, `ast_multiply()`, `ast_divide()`.
  - `stringify()`, `unstringify()`, `current_data_section_set()`, `apply_declaratives()`, `ast_inspect()`.
  - `initialize_one()`, recursive `initialize_statement()`, `initialize_table()`, `synthesize_table_refer()`, `data_category_of()`, `data_category_str()`, `valid_target()`.
  - `parser_add_declaratives()`, `new_literal(loc, literal_t, attr)`, `cbl_file_t::validate*()`, `cbl_file_lock_t::mode_set()`, figurative constant lookup, `literal_t` helpers, syntax-only mode setters, dialect/feature setters, and literal refmod/subscript validation.

## Control Flow

- Statement emission is prolog/epilog driven:
  - Each statement action normally calls `statement_begin(loc, token)`.
  - `statement_begin()` first emits the previous statement's epilog when `statement_cleanup` is true, updates source location, calls `parser_statement_begin()`, and records the prior token.
  - `statement_epilog()` checks declarative/exception overlap through `possible_ec()`, may emit declarative evaluation, and always calls `parser_check_fatal_exception()`.
  - CDF `USE` grammar sets `statement_cleanup = false` to suppress ordinary statement cleanup behavior around declarative directives.
- Name/reference resolution flows through `qname -> name`:
  - `qname` accumulates qualifiers in `name_queue`.
  - `name` builds the symbol map, tries `field_find()`, reports missing Procedure Division data items, or creates nested forward field symbols outside Procedure Division.
  - `tableish` layers subscripts and refmods onto the resolved field and calls literal validation helpers.
- Arithmetic statements build an `arith_t`:
  - `rnames` appends receiving operands to the shared `rhs` list with the current rounded mode.
  - `multiply_body` and `subtract_body` copy `rhs` into `arith_t::tgts`, then clear `rhs`.
  - Statement-level rules attach optional error labels, and `ast_multiply()`/`ast_subtract()` lower the normalized operation to parser APIs.
- File I/O statements use delayed argument objects:
  - `read_body`, `write_body`, `delete_body`, `rewrite_body`, and `start_body` initialize global/current argument containers such as `file_read_args`, `file_write_args`, `file_delete_args`, `file_rewrite_args`, and `file_start_args`.
  - Success paths call the corresponding `call_parser_file_*()` directly.
  - Conditional clauses (`AT END`, `AT EOP`, `INVALID KEY`) first flush the pending operation if ready, then generate status tests over file-status ranges.
  - Declaratives are evaluated after I/O statements, either for specific files or generally.
- `PERFORM` control flow:
  - `perform_verb` allocates current perform state.
  - Procedure form resolves labels with `label_1` and emits `parser_perform()` or `parser_perform_until()`.
  - Inline forms parse enclosed statements, then emit inline target execution counts or varying/until loops.
  - Format 3 exception form builds synthetic labels/paragraphs for `WHEN`, `OTHER`, `COMMON`, and `FINALLY`, but ends with `cbl_unimplemented("PERFORM Format 3")`.
- Search/sort/merge flow:
  - Linear and binary `SEARCH` allocate search labels, emit search-start calls, parse `WHEN` clauses into parser conditions, then close with search-end calls and free search state.
  - Table `SORT` validates `OCCURS`, fills missing sort-key fields from the table item, and calls `parser_sort()`.
  - File `SORT`/`MERGE` resolve file symbols, convert file lists or procedure targets into arrays/pointers, and call `parser_file_sort()`/`parser_file_merge()`.
- String/unstring flow:
  - `STRING` groups inputs by delimiter marker, normalizes absent delimiter to `SIZE`, then `stringify()` converts STL lists into `cbl_string_src_t` arrays for `parser_string()`.
  - `UNSTRING` collects delimiters, target/delimiter/count outputs, optional pointer and tally fields, validates count fields, and `unstringify()` marshals arrays for `parser_unstring()`.
- Intrinsic flow:
  - The scanner can return intrinsic tokens after explicit `FUNCTION` or repository lookup; otherwise function-looking names remain `NAME` and are rejected by `intrinsic_call`.
  - UDF intrinsic path validates argument count/types, clones the returning type, creates a literal call name, and emits `ast_call(..., is_function=true)`.
  - Many intrinsic alternatives allocate typed temporaries, perform local validation, then dispatch to a generic intrinsic call helper or a specialized parser intrinsic API.
- XML flow:
  - `XML GENERATE` grammar parses a rich body but both unconditional and conditional forms are marked unimplemented.
  - `XML PARSE` creates a synthetic XML label, pushes it on `xml_statements`, emits `parser_xml_parse()`, attaches ON/NOT exception handlers, and on statement end calls `parser_xml_end()`, pops the stack, and evaluates declaratives.
- `INITIALIZE` flow:
  - Grammar builds target lists via `move_tgts`, optional `WITH FILLER`, category filters, default/value/replacing metadata, then calls `initialize_statement()`.
  - Recursive helper walks groups, skips redefining members, handles filler rules, synthesizes missing table subscripts, initializes the first table occurrence, and calls `parser_initialize_table()` to replicate initialized data across table occurrences.

## State And Data Structures

- Global/current parser state used heavily:
  - `current` tracks program stack, sections, declaratives, runtime declarative flags, rounded mode, compute labels, UDF repository, and syntax context.
  - `current_division`, `current_data_section`, `cbl_syntax_only`, `cbl_dialects`, `cbl_gcobol_features`, and `statement_cleanup` affect semantic validation and emission.
  - `name_queue` stores qualified name pieces until `name`, `nume`, or `label_1` consumes them.
  - `eval_stack` appears at the chunk start for abbreviated `EVALUATE` comparison logic, using the current subject/object relop from an outer rule.
  - Shared `rhs` list accumulates arithmetic receiving operands for `rnames`.
  - `perform_current()`/`perform_alloc()`/`perform_free()` manage current `perform_t` state with targets, vary clauses, before/after mode, and synthetic exception labels.
  - `search_current()`/`search_alloc()`/`search_free()` manage current search state.
  - `xml_statements` stack tracks active XML/delete-file synthetic labels for exception-handler grammar.
  - File operation argument holders (`file_read_args`, `file_write_args`, `file_delete_args`, `file_rewrite_args`, `file_start_args`) stage work until a success or exception-clause path decides how to emit it.
- Symbol table state:
  - Field, file, label, locale, function, program, section, and typedef lookups all go through `symbol_*`, `field_*`, and `cbl_*_of()` helpers.
  - `label_add()` updates the symbol table and `procedure_definition_add()` for sections/paragraphs, while `paragraph_reference()` creates line-zero forward references and records `procedure_reference_add()`.
  - UDF repository descriptors are stored in `current.programs.top().function_repository` and `current.udfs`.
- Temporary/constant state:
  - Literals and numeric temporaries are produced with `new_literal`, `new_constant`, `new_tempnumeric`, `new_tempnumeric_float`, `new_alphanumeric`, `new_temporary`, and `new_reference`.
  - Figurative constants rely on fixed symbol-table positions via `constant_index()`.
  - `wsclear()` stores a static initialization-default value and marks the current program as needing initial handling.
- Declarative state:
  - `current.declaratives` stores exception declaratives; `current.declaratives.runtime.ena/dcl` are passed into statement prologs.
  - CDF `USE` entries add `cbl_declarative_t` records with exception type, file list, file mode, global flag, and section id.
  - `parser_add_declaratives()` writes a generated `declaratives.<program>.h` file with static file-list and declarative arrays.

## Dependencies

- Parser and AST emission functions are defined outside this chunk or elsewhere in the file: `parser_*`, `ast_file_status_between`, `parser_logop`, `parser_if/else/fi`, `parser_label_goto`, `parser_perform*`, `parser_file_*`, `parser_intrinsic_*`, `intrinsic_call_*`, `move_corresponding`, `corresponding_arith_fields`, `valid_move`, `determine_intermediate_type`, and many field/type predicates.
- Symbol table APIs are required throughout: `symbol_find`, `symbol_field_add`, `symbol_field_forward_add`, `symbol_label_add`, `symbol_file`, `symbol_file_record`, `symbol_record_file`, `symbol_locale`, `symbol_typedef`, `symbol_program`, `symbol_function`, `symbols_begin/end`, `field_index`, `symbol_index`, `symbol_at`, and location setters/getters.
- GCC internals and numeric libraries are used for compile-time/numeric expression handling: `REAL_VALUE_TYPE`, `real_from_string3`, `real_arithmetic`, `real_convert`, `real_to_integer`, `real_identical`, `TYPE_MODE`, `float_type_node`, `float128_type_node`, and GCC diagnostics/assert helpers.
- Standard C++ containers and algorithms are pervasive: `std::vector`, `std::list`, `std::copy`, `std::transform`, `std::find`, `std::find_if`, `std::for_each`, `std::copy_if`, `std::accumulate`, `std::inserter`, and stream output for generated declarative headers.
- Dialect and feature checks depend on external policy helpers such as `dialect_ok`, `dialect_not_ok`, `dialect_ibm`, `cobol_gcobol_feature_set`, `iso_cobol_word`, and `cdf_tokens`.
- Cross-chunk grammar dependencies include earlier definitions of expression grammar (`expr`, `bool_expr`, `rel_term`, `rounded`, `alpha_val`, `by_value_arg`, `exit_with`, division/paragraph grammar) and later helpers for table bounds such as `literal_subscript_oob()`.

## Risks And Notable Behaviors

- Several grammar paths are explicitly unimplemented but still parse partial syntax:
  - `PERFORM Format 3`, `DELETE FILE RETRY`, `SET LENGTH OF`, `SET ... TO LOCALE`, `SET LOCALE ... TO`, `XML GENERATE`, `BASECONVERT`, `STANDARD-COMPARE`, selected boolean/national intrinsics, `NUMVAL_C LOCALE`, NX/DBCS/hex-national/hex-unicode literals, and altered `GO TO` format 3.
- Some visible defects or suspicious behaviors:
  - `advance_by: scalar lines` has an inline `BUG: should accept reference`.
  - `FORMATTED_DATETIME` with three parsed expressions appears to call `intrinsic_call_4()` with a static zero for both third and fourth arguments, not with parsed `$r3`.
  - `FORMATTED_TIME` three-argument path creates an alphanumeric named `"FORMATTED-DATETIME"`, likely a copy/paste naming error.
  - `USUBSTR` dispatches to `FORMATTED_DATETIME` token in `intrinsic_call_3()`, likely wrong intrinsic id.
  - `TEST_NUMVAL_C` creates a temporary named `"parser_intrinsic_subst($$,"`, likely accidental debug/copy text.
  - `numstr2i()` boolean radix shifting uses `integer << (p - input)` per bit, which looks unusual for normal binary accumulation.
  - `internal_ebcdic_lock()` is commented out and does not set `internal_ebcdic_locked`.
- Error-recovery and shared mutable state risks:
  - Shared lists/stacks (`rhs`, `xml_statements`, file operation args, perform/search state) must be cleared or popped on every successful and error path. `YYERROR` paths inside partially built statements may leave staged state unless Bison cleanup or outer code handles it.
  - `move_tgt` literal/constant alternatives report errors but do not always `YYERROR`; callers add targets only when non-null, so an invalid target can degrade to an empty/partial target list.
  - Many generated arrays allocate with `new[]` and are passed to parser APIs without visible ownership cleanup in this chunk.
  - `parser_add_declaratives()` writes `declaratives.<program>.h` in the current working directory and uses static counters in stream operators, making repeated generation order-sensitive.
- Validation behavior is uneven by design:
  - Literal subscripts/refmods are validated at parse time, while dynamic bounds are deferred.
  - Some diagnostics are warnings or `cbl_unimplementedw()` without immediate `YYERROR`; other unimplemented features hard-error.
  - `name` creates forward field references before Procedure Division but hard-errors in Procedure Division, so behavior depends strongly on `current_division`.
- Dialect-sensitive token handling can change parse surface:
  - `current_tokens_t::tokenset_t::find()` excludes some CDF names and IBM non-reserved names from ordinary tokenization, and only returns intrinsic tokens when `include_intrinsics` is true or the word is an ISO/context word.
  - `cobol_dialect_set(dialect_gnu_e)` dynamically equates `BINARY-DOUBLE` to `BINARY-C-LONG`.

## Unresolved Cross-Chunk References

- The chunk begins mid-rule at `eval_abbrs AND '(' eval_abbr ')'`, so the surrounding `EVALUATE` grammar, `eval_stack` setup/teardown, `rel_term`, and boolean-expression definitions are in a previous chunk.
- Arithmetic `ADD`, `COMPUTE`, `DIVIDE`, expression grammar, rounded-mode grammar, and `alpha_val`/`by_value_arg` definitions are outside this range but are required for rules and helpers here.
- Type definitions for parser semantic structs and lists (`arith_t`, `perform_t`, `tgt_list_t`, `refer_list_t`, `file_list_t`, `ffi_args_t`, `cbl_inspect_*`, `unstring_*`, `init_statement_t`, `category_map_t`, `locale_tgt_t`, etc.) are not in this chunk.
- Most lowering APIs called by grammar actions are external to this chunk, especially `parser_*`, `ast_*` file-status helpers, intrinsic validators, file operation argument classes, and symbol table internals.
- `literal_subscript_oob()` is only declared in this chunk; its implementation and exact table-bound behavior are in another chunk.
- Grammar continues after this chunk beyond the visible `literal_subscripts_valid()` body, so the final behavior of literal subscript validation and any later parser helpers must be read from the next chunk.
