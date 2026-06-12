# Research: sources/gcc/gcc/cobol/parse.y

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_17ec51adb41e_0001: lines 1-6941
- chunk_164683ff5cfa_0002: lines 6942-14159
- chunk_213cbc24ec8c_0003: lines 14160-14429

## Synthesized Findings

### chunk_17ec51adb41e_0001 lines 1-6941

# Chunk Research: chunk_17ec51adb41e_0001

Source path: `sources/gcc/gcc/cobol/parse.y`  
Line range: 1-6941

## Scope

This chunk covers the beginning of the GCC COBOL Bison grammar and semantic action file through the first part of the `EVALUATE` statement grammar. It includes:

- Parser-visible C++ declarations in `%code requires`.
- Parser implementation includes and helper functions before the grammar.
- Token, type, union, printer, precedence, and Bison parser configuration declarations.
- Grammar from `top` through COBOL program/environment/data/procedure setup.
- File-control, configuration, special-names, data division, file/data description, procedure header/declaratives/sentence dispatch.
- Statement implementations for `ACCEPT`, `ADD`, `ALLOCATE`, `COMPUTE`, `DISPLAY`, `EXHIBIT`, `DIVIDE`, `CONTINUE`, `EXIT`/`GOBACK`, `FREE`, conditional expressions, `IF`, and most of `EVALUATE`.

The chunk ends at line 6941 in the middle of the `eval_abbrs` production.

## APIs And Data Structures

The `%code requires` block exposes parser semantic-value types to generated headers. Important local types include:

- `radix_t`, used for numeric literal interpretation (`decimal_e`, `hexadecimal_e`, `boolean_e`).
- `accept_func_t`, used by `accept_body` to communicate whether an `ACCEPT` statement is already fully handled or needs post-processing.
- `locale_tgt_t`, a small container for `SET LOCALE` targets. It stores either system/user default selection or explicit locale category tokens.
- `literal_t`, the parser representation of quoted and prefixed literals. It tracks symbol index, encoding, prefix, length, and data pointer, and provides `set`, `set_data`, `set_prefix`, `compatible_prefix`, and `encode_as`.
- Relation/condition helpers such as `acrc_t`, `rel_term_type`, `log_expr_t`, and `label_pair_t`.
- Collections based on `Elem_list_t<E>`, including label, key, declarative, exception, and symbol-index lists.
- Data-category and initialization helpers: `data_category_t`, `category_map_t`, `substitution_t`, `init_statement_t`.
- Semantic payload structs in `%union`, including file/key/select descriptors, arithmetic statement objects, FFI/call argument objects, inspect/string/unstring state, XML state, options, locale phrases, and procedure-related arguments.

The grammar actions call many parser/backend APIs that are defined outside this chunk. High-frequency dependencies include:

- Program/division state: `parser_division`, `parser_enter_program`, `procedure_division_ready`, `data_division_ready`, `mode_syntax_only`, `current.new_program`, `current.end_program`.
- Symbol APIs: `symbol_table_init`, `field_add`, `field_alloc`, `field_find`, `symbol_field`, `symbol_field_add`, `symbol_file_same_record_area`, `symbol_special_add`, `symbol_alphabet_add`, `symbol_locale_add`, `update_symbol_map`.
- AST/parser emission: `ast_add`, `ast_divide`, `ast_end_program`, `ast_enter_paragraph`, `ast_first_statement`, `parser_assign`, `parser_display`, `parser_accept_*`, `parser_relop`, `parser_logop`, `parser_if`, `parser_else`, `parser_fi`, `parser_label_goto`, `parser_label_label`, `parser_exit*`, `parser_allocate`, `parser_free`.
- Diagnostics and dialect gating: `error_msg`, `cbl_message`, `cbl_unimplemented`, `cbl_unimplementedw`, `dialect_ok`, `max_errors_exceeded`.
- Numeric and picture helpers: `numstr2i`, `real_to_integer`, `string_of`, `field_type_update`, `type_capacity`, `is_numeric_edited`, `digits_of_picture`, `rdigits_of_picture`, `length_of_picture`, `uniform_picture`, `current_encoding`, `symbol_decimal_point`.

## Control Flow

Parsing starts at `top`, accepting either `programs` alone or `programs end_program`. `top` calls `goodnight_gracie()` and aborts on accumulated parse errors. `programs` chains one or more `program` units, with optional explicit `end_program` boundaries.

`program` parses `id_div options_para env_div data_div`, then checks data-division readiness. If the data division is not ready it switches to procedure syntax-only mode, sets `current_division` to `procedure_div_e`, and parses `procedure_div`.

Identification division rules initialize program/function state. `program_id` and `function_id` lock EBCDIC state, enter the identification division, validate `main` option restrictions, initialize the symbol table if needed, call `current.new_program`, and detect duplicate program/function definitions. Function IDs also reject intrinsic-function names and register user-defined functions with `current.udf_add`.

The options paragraph applies compiler/runtime semantic options as soon as parsed. Supported options include arithmetic mode, default rounding mode, entry convention, binary/decimal high-order settings, intermediate rounding, and initial section values. Several alternatives deliberately emit unimplemented warnings or errors.

Environment division parses input-output and configuration sections. `SELECT` clauses are accumulated as bitmasks and file prototypes, then validated for duplicate clauses, organization/key/access consistency, lock constraints, and missing `ASSIGN`. Successful file definitions are installed through `file_add`, and key-field parentage is fixed afterward.

Configuration handling covers repository declarations, source/object computer clauses, collating sequence, character classification, special names, alphabet definitions, classes/domains, currency sign, decimal point, locales, UPSI switches, and device mnemonics. Many clauses are syntax-checked but ignored or marked unimplemented.

Data division switches `current_data_section` for file, working-storage, local-storage, and linkage sections. File descriptions set FD/SD context, file record-size metadata, codesets, external/global attributes, and record descriptions. Data descriptions build and mutate `cbl_field_t` entries through level rules, constants, level 78/88 conditions, level 66 renames, and normal data clauses.

Data clause processing is stateful. A data item is allocated by `level_name`, made the `current_field`, then each clause mutates that field. `data_clauses` enforces repeated-clause errors, `REDEFINES` placement, `GLOBAL`/`EXTERNAL` conflict, `TYPE`/`SAME AS` exclusivity, numeric/sign compatibility, and justifiability. After all clauses, `data_descr1` finalizes capacity, signed/separate behavior, packed and binary sizes, initial value compatibility, condition-name domains, and related validation.

Procedure division readiness is checked before statements are parsed. The procedure header supports `USING`, `RETURNING`, by-reference/value procedure arguments, optional parameters, and validates that returning fields are in linkage. Declaratives temporarily clear enabled exceptions, emit a jump to `_end_declaratives`, parse declarative sentences, restore exception state, and enter an implicit section afterward.

Statement parsing is centralized in `statement`, which dispatches to many statement-specific nonterminals. In this chunk, full or partial implementations include `ACCEPT`, arithmetic statements (`ADD`, `COMPUTE`, `DIVIDE`), `ALLOCATE`, `DISPLAY`, `EXHIBIT`, `CONTINUE`, `EXIT`/`GOBACK`, `FREE`, condition expressions, `IF`, and most of `EVALUATE`. Other statement names are referenced here but their grammar bodies are later in the file.

Conditional expressions are compiled immediately into temporary conditional fields. `simple_cond`, `kind_of_name`, `rel_expr`, `log_expr`, and `rel_abbr` cooperate through `current.antecedent()` to support COBOL abbreviated relation conditions. `IF` emits `parser_if`, `parser_else`, and `parser_fi`. `EVALUATE` uses `eval_stack` to accumulate subjects, write `WHEN` and target labels, compare WHEN objects against subjects, and branch to the done label.

## State Mutations

Major mutable parser state visible in this chunk:

- `current_division` is set as divisions are entered and controls lookup/error behavior.
- `current_data_section` is set per data section and reset after `data_sections`.
- `current` owns active program, options, UDF repository, typedefs, locale/alphabet encoding choices, declarative flags, exception-cache state, compute labels, and program nesting.
- The global symbol table is initialized, populated, and queried throughout program IDs, files, data descriptions, special names, labels, and temporaries.
- `current_field()` is repeatedly set by `level_name` and then modified by data clauses, picture clauses, usage clauses, values, `OCCURS`, `REDEFINES`, and `SAME AS`.
- File-description state uses `file_section_fd` and installed file symbols to update file metadata and default record areas.
- `rhs`, `performs`, `eval_stack`, `name_queue`, `data_clause_locations`, `next_sentence`, CDF token/value state, and enabled-exception state are consumed or mutated by grammar actions.
- Temporaries are freed after each sentence via `symbol_temporaries_free`; per-statement temporary alphanumerics are passed to `parser_statement_end`.

## Dependencies

This chunk depends on GCC internals and the COBOL front-end support layer:

- Headers: `config.h`, `cobol-system.h`, `coretypes.h`, `tree.h`, `cdfval.h`, `util.h`, `cbldiag.h`, `symbols.h`, `inspect.h`, `genapi.h`, `parse_ante.h`, and libgcobol headers for I/O, exceptions, common definitions, and charmaps.
- GCC tree/REAL APIs: `REAL_VALUE_TYPE`, `real_to_decimal`, `real_to_integer`, `real_from_integer`, `build_real`, `TREE_REAL_CST_PTR`, `float128_type_node`, `ptr_type_node`, and `int_size_in_bytes`.
- Bison features: `%locations`, typed `%union`, `%printer`, `%token-table`, verbose parse errors, declared `%expect 6`, and Bison version requirement `3.5.1`.
- Lexer cooperation: many comments indicate the lexer swallows optional words or maps context-sensitive phrases, such as `IS/ARE`, `RELATIVE ... KEY`, `SIMPLE_EXIT`, `EXCEPTION` variants, `NAME88`, `FUNCTION_UDF`, and picture tokens.

## Risks And Edge Cases

- The file is highly action-driven. Many grammar reductions immediately mutate global state, making parse recovery and partial parsing risky.
- Several semantic paths call `YYERROR` after state mutations, which may leave partially installed symbols, fields, labels, or file data unless later cleanup handles them.
- Memory ownership is mixed. Actions allocate with `new`, `new[]`, `xrealloc`, and symbol-table ownership conventions. Some temporary lists are explicitly deleted or cleared, while many objects are handed to parser/symbol APIs.
- `literal_t::set_data` has special handling for prefix `Z`, allocating a new buffer and extending length. Consumers must know whether `data` is borrowed, symbol-owned, or newly allocated.
- `select_clauses` uses bitmasks plus temporary `cbl_file_t` instances; duplicate handling and alternates rely on careful ordering and deletes of temporary files.
- Data description finalization is especially fragile: picture, usage, sign, value, `REDEFINES`, `SAME AS`, typedef, and group inheritance interact through current-field side effects.
- Some clauses are accepted but ignored or unimplemented, including screen section, function prototype, class/interface/property repository entries, ASSIGN TO DEVICE, CODE-SET, LINAGE, REPORT WRITER, boolean type, pointer-to, and several locale/default variants.
- Many validation rules use assertions (`assert`, `gcc_assert`, `gcc_unreachable`) for conditions that depend on lexer/parser cooperation. Malformed recovery paths may hit internal failures.
- Conditional expression parsing uses `current.antecedent()` and static local temporaries in abbreviation rules. Incorrect reset timing can affect abbreviated relation semantics.
- The requested chunk cuts off in the middle of an `eval_abbrs` production, so the complete EVALUATE abbreviation grammar and any cleanup/error behavior are not visible here.

## Unresolved Cross-Chunk References

- `eval_abbrs` continues after line 6941 with additional `AND`/parenthesized alternatives and final rule termination in the next chunk.
- The common reference/name grammar continues after this chunk. Types referenced here but not fully visible include `scalar`, `subscripts`, `refmod`, `num_value`, `rnames`, `vargs`, `typename`, `name`, `qname`, and related name-queue behavior.
- The `statement` dispatch references many statement grammars whose bodies are later or outside this line range: `alter`, `call`, `cancel`, `close`, `delete`, `entry`, `go_to`, `initialize`, `inspect`, `merge`, `move`, `multiply`, `open`, `return_stmt`, `perform`, `raise`, `read`, `release`, `resume`, `rewrite`, `search`, `set`, `sort`, `start`, `stop`, `string`, `subtract`, `unstring`, `write`, `xmlgenerate`, and `xmlparse`.
- Helper implementations declared or used here are later in this source file or in other compilation units: `literal_t::symbol_name`, `literal_t::set_prefix`, `data_category_str`, `numstr2i`, `initialize_allocated`, `initialize_statement`, file validation methods, `eval_subject_t` methods, and other parser support classes.
- The post-grammar implementation section beginning after the second `%%` is outside this chunk and likely defines several classes and helper methods used by the grammar actions.


### chunk_164683ff5cfa_0002 lines 6942-14159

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


### chunk_213cbc24ec8c_0003 lines 14160-14429

# Chunk Research: chunk_213cbc24ec8c_0003

Source path: `sources/gcc/gcc/cobol/parse.y`  
Line range: 14160-14429

## Scope

This chunk covers parser helper code rather than grammar productions. It begins at the tail of a prior subscript-bounds helper, defines small semantic validators for references, implements the out-of-line methods for `eval_subject_t`, and defines `field_binary_usage`, the helper that applies COBOL binary/packed `USAGE` clauses to the current field.

The main behavior exposed by this range is semantic checking and code-generation setup for grammar actions elsewhere in `parse.y`: subscript/refmod diagnostics, pointer/numeric/integer requirements, `EVALUATE` subject/object comparison lowering, and binary field type/capacity inference.

## APIs And Helpers

- `subscript_dimension_error(YYLTYPE loc, size_t nsub, const cbl_refer_t *scalar)` emits a dimension-count diagnostic for a reference. If `dimensions(scalar->field)` is zero it reports that the item has no dimensions; otherwise it reports the required dimension count.
- `reject_refmod(YYLTYPE loc, const cbl_refer_t& scalar)` rejects reference-modified operands by checking `scalar.is_refmod_reference()` and emitting `"<name> cannot be reference-modified here"`.
- `require_pointer(YYLTYPE loc, const cbl_refer_t& scalar)` validates `scalar.field->type == FldPointer`; on failure it emits a `USAGE POINTER` diagnostic and returns `false`.
- `require_numeric(YYLTYPE loc, const cbl_refer_t& scalar)` validates `is_numeric(scalar.field)`; on failure it emits a numeric `USAGE` diagnostic and returns `false`.
- `require_integer(YYLTYPE loc, const cbl_refer_t& scalar)` adds an integer-literal check for literal fields via `is_literal` and `is_integer_literal`, then delegates to `require_numeric`.
- `eval_subject_t::eval_subject_t()` creates a conditional temporary result, creates three labels named from the `when`, `yeah`, and `done` skeletons, and initializes `pcol` to `columns.begin()`.
- `eval_subject_t::label(const char skel[])` creates a `LblEvaluate` label at `yylineno`, names it `_eval_<skel>_<symbol-count>`, and registers it through `symbol_label_add(PROGRAM, &label)`.
- `eval_subject_t::compatible(const cbl_field_t *object) const` checks whether the current subject column can be compared with an object field. Exact type matches pass; conditional subjects require conditional objects; non-conditional subjects reject conditional objects but otherwise allow differing non-conditional types.
- `eval_subject_t::compare(int token)` handles `WHEN ANY`, `WHEN TRUE`, and `WHEN FALSE` comparisons against the current subject column.
- `eval_subject_t::compare(relop_t op, const cbl_refer_t& object, bool deciding)` lowers an explicit relational operation for a non-conditional subject and returns either the shared `result` field or a fresh conditional temporary.
- `eval_subject_t::compare(const cbl_refer_t& object, const cbl_refer_t& object2)` handles equality, conditional xnor, and `THRU` range comparisons for the current `EVALUATE` subject.
- `field_binary_usage(YYLTYPE loc, cbl_field_t *field, cbl_field_type_t type, uint32_t capacity, bool signable)` applies a binary or packed usage type to a field, updating attributes, field type, data capacity, blank initial data, and dialect diagnostics as needed. It returns the final `field->type`.

## Control Flow

- The opening lines are the end of an out-of-bounds subscript validator from the previous chunk. After emitting a detailed out-of-range message, it returns `false`; otherwise the helper returns `true`.
- The reference validators are straight-line checks used by grammar actions. They do not call `YYERROR` themselves; callers decide whether a failed boolean should abort the parse action.
- `eval_subject_t` construction is performed when the grammar allocates an `EVALUATE` stack frame. Label creation depends on the current parser line and current symbol-table length.
- `compatible` assumes `pcol` is valid and the current subject has a field. Its asserts mean callers must first verify that a subject column exists when they are parsing variable-length `WHEN ... ALSO ...` object lists.
- `compare(int token)` maps `ANY` to a trivially true conditional by computing true AND true. `TRUE_kw` falls through into the `FALSE_kw` case after switching the comparison register to the true register. The true/false path requires the current subject to be conditional and computes xnor between the subject and the selected true/false field.
- `compare(relop_t, object, deciding)` first checks compatibility, then rejects conditional subjects for explicit relational operations. If `deciding` is true it reuses the object-level `result`; otherwise it creates a fresh conditional temporary for abbreviated logical combinations. On failure it optionally emits a `yydebug` message and returns `nullptr`.
- `compare(object, object2)` first checks compatibility against the first object, then the optional second object. Conditional subjects are compared by xnor and cannot have `object2`. Non-conditional two-object comparisons implement `object <= subject AND subject <= object2`, matching `WHEN a THRU b`. Single-object non-conditional comparisons use equality.
- `field_binary_usage` starts with `infer = true`, then special-cases `FldNumericBinary`, `FldNumericBin5`, and `FldPacked`. `FldNumericBinary` sets `big_endian_e` and intentionally falls through to the `FldNumericBin5` logic.
- For binary/bin5 fields with existing capacity, the helper assumes a prior `PICTURE` and switches on the current field type. Alphanumeric pictures are accepted as a Micro Focus `COMP-X` extension, converted to the requested type, made non-signable, and capacity is converted from bytes to characters using `codeset.stride()`. Numeric-display pictures are converted to the binary type and capacity is recalculated from digit count. Invalid fields are assigned the requested type and explicit capacity.
- For `FldPacked`, the helper treats this branch as `COMP-6`, asserts the scanner did not pass a signable packed-decimal spelling, sets `separate_e`, checks the `MfComp6` dialect extension, then either updates type and packed capacity or reports a packed-decimal/PICTURE conflict.
- If no special branch consumed the request, the final `infer` block updates the field type and, when `capacity > 0`, rejects pre-existing capacity as a binary/PICTURE conflict, applies `signable_e` when requested, and sets the requested capacity.

## State And Data Dependencies

- All diagnostics depend on Bison location state `YYLTYPE loc` and the parser diagnostic API `error_msg`.
- Reference validators depend on `cbl_refer_t` methods and fields: `field`, `name()`, `is_refmod_reference()`, and literal/type predicates from elsewhere.
- Subscript diagnostics depend on `dimensions(cbl_field_t *)`, field names, and reference names. The preceding out-of-bounds helper also depends on `occurs.bounds` and formatted subscript names from the earlier chunk.
- `eval_subject_t` state is declared in `parse_ante.h`: `labels`, `result`, `abbr_relop`, `columns`, and iterator `pcol`. Inline methods outside this chunk append subjects, rewind columns, advance `pcol`, call `parser_if`/`parser_else`/`parser_fi`, and jump to the next `WHEN` label.
- `EVALUATE` lowering depends on global parser/codegen helpers and registers: `new_temporary`, `very_true_register`, `very_false_register`, `field_at`, `parser_logop`, `parser_relop`, `parser_label_label`, `parser_label_goto`, and `symbol_label_add`.
- Label generation depends on `PROGRAM`, `LblEvaluate`, `yylineno`, `symbols_begin()`, `symbols_end()`, `HOST_SIZE_T_PRINT_UNSIGNED`, and `fmt_size_t`.
- `field_binary_usage` mutates `cbl_field_t` state: `type`, `usage` indirectly through `symbol_field_type_update`, `attr`, `data.capacity()`, `data.digits`, `data.rdigits`, `codeset`, and initial data via `blank_initial`.
- Binary and packed typing depends on `symbol_field_type_update`, `type_capacity`, `dialect_ok`, `gcc_assert`, `is_numeric`, `is_literal`, `is_integer_literal`, `is_conditional`, and constants/attributes such as `FldNumericBinary`, `FldNumericBin5`, `FldAlphanumeric`, `FldNumericDisplay`, `FldInvalid`, `FldPacked`, `FldPointer`, `FldConditional`, `big_endian_e`, `signable_e`, and `separate_e`.

## Dependencies And Call Sites

- `field_binary_usage` is called by `usage BINARY_INTEGER ... is_signed` and `usage COMPUTATIONAL ... native` grammar actions around lines 4785 and 4792. The caller then passes the returned type through the surrounding `usage_clause` type-update path.
- `subscript_dimension_error` is called from table/scalar grammar paths around lines 5898, 6981, 6992, 7574, 7798, and 8367 when a reference has too many, too few, or inapplicable subscripts.
- `reject_refmod` is used in `RETURNING`, `BASED`, `FREE`, and `ADDRESS OF` contexts around lines 5917, 5928, 5929, 6346, and 6352.
- `require_pointer` is used by pointer-returning/based procedure grammar around lines 5918 and 5931.
- `require_integer` is used for reference-modification bounds and other integer-only expressions around lines 7028, 7029, 7035, 7743, and 7752.
- `require_numeric` is used directly through a validation lambda around line 10888 as well as through `require_integer`.
- `eval_subject_t` methods are driven by the `evaluate`, `eval_subjects`, `eval_when`, `eval_obj_col`, `eval_abbrs`, and `eval_abbr` grammar productions around lines 6699-6971. Those productions manage subject/object counts, report incomplete or excessive `WHEN` phrases, and call the compare/decide helpers in this chunk.
- `parser_logop` and `parser_relop` require conditional targets; this chunk satisfies that by allocating `FldConditional` temporaries for `eval_subject_t::result`, abbreviated comparisons, and range endpoints.

## Risks And Edge Cases

- `subscript_dimension_error` assumes `scalar` and `scalar->field` are non-null. Callers must not pass failed or empty references.
- `reject_refmod`, `require_pointer`, `require_numeric`, and `require_integer` only emit diagnostics and return status. Callers that ignore the return value may continue after semantic errors.
- `require_integer` checks integer-ness only for literal fields; non-literal numeric fields pass even if they may contain fractional values at runtime. That appears intentional for COBOL data-item validation but is a semantic boundary worth preserving.
- `eval_subject_t::compatible` permits comparison between different non-conditional concrete types. Later `parser_relop`/`cobol_compare_relop` must handle conversions and invalid combinations correctly.
- Several `eval_subject_t` methods rely on asserts for internal invariants, especially valid `pcol`, conditional subjects for TRUE/FALSE, and no `object2` for conditional subjects. In non-assert builds, bad grammar-state coordination could become codegen misuse rather than an early abort.
- `eval_subject_t::compare(relop_t, ...)` returns `nullptr` for conditional subjects or incompatibility. Some grammar paths check and call `YYERROR`, but `decide(relop_t, ...)` in `parse_ante.h` advances `pcol` even when comparison failed, so caller-side diagnostics are important.
- `field_binary_usage` sets `big_endian_e` for `FldNumericBinary` before knowing whether the later update succeeds. If type update fails silently in an unhandled branch, the attribute may remain on a field that later reports an error elsewhere.
- The `FldInvalid` branch in binary/bin5 handling asserts the final type is `FldNumericBin5`, even though this branch is reachable from the `FldNumericBinary` fallthrough. This may rely on caller capacity/type combinations or `symbol_field_type_update` behavior outside the chunk and should be checked in file-level analysis.
- Capacity conversion divides by `field->codeset.stride()`. Correctness assumes stride is nonzero and already initialized consistently by PICTURE or VALUE parsing.
- `FldPacked` sets `separate_e` before confirming `symbol_field_type_update` succeeds. A conflict leaves a diagnostic, but the field has already been mutated.
- `field_binary_usage` often calls `symbol_field_type_update` without checking the boolean result outside the packed branch. Some conflicts may be reported later by surrounding `field_type_update` or capacity checks rather than at the exact mutation point.

## Unresolved Cross-Chunk References

- The complete subscript range validator begins before line 14160, so its inputs, loop structure, and full out-of-bounds rules are outside this chunk.
- The `eval_subject_t` class definition and inline `decide`, `decided`, label-writing, append, and rewind methods are in `parse_ante.h`, not this source range.
- The grammar productions that call these helpers are outside this chunk, especially `EVALUATE` handling around lines 6699-6971 and `USAGE` parsing around lines 4760-4820.
- The implementations and exact failure modes of `parser_logop`, `parser_relop`, `parser_if`, `parser_else`, `parser_fi`, and `parser_label_goto` are outside `parse.y`.
- `symbol_field_type_update`, `type_capacity`, `blank_initial`, and charset/capacity semantics are defined in other files or earlier included code and determine whether `field_binary_usage` mutations are fully valid.
- Dialect feature controls for `MfCompX` and `MfComp6` are not visible here; this chunk only invokes `dialect_ok`.
- The scanner mapping from COBOL spellings such as `COMP`, `COMP-5`, `COMP-X`, `COMP-6`, `PACKED-DECIMAL`, and `BINARY-INTEGER` to `type`, `capacity`, and `signable` inputs is outside this range.

