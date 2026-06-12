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
