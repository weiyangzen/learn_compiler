# Research: sources/gcc/gcc/cobol/parse_ante.h

## Purpose

`parse_ante.h` is the main parser-support header included ahead of the COBOL grammar implementation. It centralizes parser-visible global state, lightweight semantic helpers, and a large set of small data structures that let grammar actions defer or aggregate work before handing it to lower-level `parser_*` code-generation/IR routines. The file is effectively the semantic glue between `parse.y`, the symbol table, scanner-produced semantic values, and runtime/codegen entry points.

## Important APIs/data structures

- Parser/scanner globals:
  - `yylloc`, `yylineno`, `yytext`, `yychar`, `yylex()`, `yydebug`.
  - `YYLLOC_DEFAULT` is overridden to update locations, notify file-status changes, and call `location_set`.
- Parse-error and division/data-section state:
  - `current_division`, `current_data_section`, `nparse_error`.
  - `parse_error_inc()`, `parse_error_count()`, `in_procedure_division()`, `in_file_section()`, `current_data_section_set(...)`.
- Clause and name helpers:
  - `data_clause_t`, `data_clause_locations`, `has_clause(...)`, `namcpy(...)`, `dequote(...)`, `literal_of(...)`.
- Deferred file-operation argument holders:
  - `file_delete_args_t`, `file_read_args_t`, `file_return_args_t`, `file_rewrite_args_t`, `file_start_args_t`, `file_write_args_t`.
  - These collect arguments during grammar reduction and later call `parser_file_*`.
- Expression and statement support:
  - `arith_t` holds arithmetic sources/targets plus error labels.
  - `log_expr_t` models deferred `AND`/`OR` resolution for boolean conditions.
  - `perform_t` and search helpers maintain nested `PERFORM`/`SEARCH` context.
- EVALUATE support:
  - `evaluate_elem_t`, `eval_subject_t`, and `evaluate_t` accumulate subject/object/condition columns and labels.
- Name-queue and reference collections:
  - `tee_up_name(...)`, `teed_up_names()`, `refer_list_t`, `refer_marked_list_t`, `refer_collection_t`, `field_list_t`, `file_list_t`.
- Program-global context:
  - `prog_descr_t` stores per-program repository functions, locales, options, section/paragraph labels, collating sequence, and encoding defaults.
  - `program_stack_t` manages nesting and pending program modifiers.
  - `current_t` is the top-level mutable semantic context for the current compilation.
- Field/file utilities:
  - `new_tempnumeric*`, `new_literal(...)`, `field_add(...)`, `file_add(...)`, `field_type_update(...)`, `field_capacity_error(...)`, `valid_redefine(...)`.
- Intrinsic-call dispatch wrappers:
  - `intrinsic_call_0` through `intrinsic_call_4` validate arguments and invoke `parser_intrinsic_call_*`.

## Control flow

The grammar uses this header’s helpers as a semantic runtime. Token locations arrive through `YYLLOC_DEFAULT`, which also drains deferred file-enter/file-leave notifications from the scanner. As productions reduce, the grammar updates division and section state, allocates symbol-table-backed fields/files, and stages work in temporary objects such as `arith_t`, `evaluate_t`, or file-operation argument holders.

A recurring pattern is deferred emission. For example, file statements parse arguments first into `file_*_args` singletons, then emit the actual `parser_file_*` call only when the grammar knows whether the statement is sequential, random, or has associated error-handling clauses. Similar staging happens for boolean expressions, where `log_expr_t` delays `OR` resolution until a full precedence-aware condition is available.

Program-level flow is also tracked here. `program_stack_t` and `current_t` maintain nested program descriptors, current paragraph/section labels, declarative labels, repository functions, exception settings, and options. Entry into sections/paragraphs funnels through `ast_enter_section`, `ast_exit_section`, and `ast_enter_paragraph`, which both update semantic state and emit parser callbacks. Before the Procedure Division is accepted, `data_division_ready()` finalizes symbol installation and literal bootstrap fields; `procedure_division_ready(...)` validates function/program requirements such as `RETURNING`.

## Dependencies

- C and C++ standard headers: `cassert`, `cstring`, `cstdio`, STL containers/algorithms.
- Bison/Flex-generated parser interface via `YYLTYPE`, `yylex`, location macros.
- COBOL-specific types and routines referenced throughout:
  - `cbl_field_t`, `cbl_refer_t`, `cbl_file_t`, `cbl_label_t`, `function_descr_t`, `cbl_options_t`, `cbl_locale_t`, `symbol_elem_t`.
  - Symbol-table operations such as `symbol_field_add`, `symbol_find`, `symbol_file_add`, `symbols_update`, `symbol_redefines`, `symbol_locale_add`.
  - Parser/codegen hooks such as `parser_move`, `parser_add`, `parser_subtract`, `parser_relop`, `parser_logop`, `parser_enter_section`, `parser_file_*`, `parser_intrinsic_call_*`.
- Scanner-side cooperation:
  - `input_file_status_notify()`, `need_nume_set(...)`, `original_picture()`, `original_number()`.

## Integration points

- `parse.y` includes this file directly and relies on its globals and inline helpers during grammar actions.
- `scan.l` and `scan_ante.h` feed parser state indirectly through `yylloc`, deferred file notifications, and token classification conventions such as `NUME`, `NAME88`, literal storage, and repository-function tokens.
- Symbol-table and semantic object creation are tightly coupled: almost every nontrivial helper converts scanner/parser artifacts into `symbol_*` entries or `parser_*` calls.
- Lower-level codegen/IR entry points are not implemented here, but this header shapes exactly when and with what validated arguments they are called.

## Risks

- Heavy reliance on global mutable state (`current_division`, `current`, `next_sentence`, singleton file-arg holders) makes control flow fragile and non-reentrant.
- Many helpers assume invariants with `assert` or `gcc_unreachable`; malformed intermediate state could become hard failures rather than recoverable diagnostics.
- Deferred singletons for file I/O statements are explicitly justified by sequential grammar assumptions; any future grammar change that allows interleaving could break those assumptions.
- The header is very large and mixes unrelated concerns: location handling, symbol management, expression lowering, field validation, and program-stack state. That raises coupling and regression risk.
- Several semantic checks depend on side effects already performed elsewhere, for example symbol-table population or current field/program tracking. Incorrect call ordering could produce misleading diagnostics.

## Test/build signals

- The file is intended for inclusion by the parser and references `parse.y`-only constructs, so successful build requires coherent Bison-generated parser symbols and all downstream semantic routines.
- Diagnostic-oriented helpers (`error_msg`, `yyerror`, `dbgmsg`) indicate that parser tests should exercise ambiguous names, invalid redefines, invalid intrinsic parameters, section transitions, and deferred file-I/O forms.
- `data_division_ready()` and `procedure_division_ready(...)` are natural build/parse checkpoints: failures there likely surface late integration issues between grammar actions, symbol finalization, and codegen preparation.
