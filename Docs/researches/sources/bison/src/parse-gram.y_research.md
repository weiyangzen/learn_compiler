# Research: sources/bison/src/parse-gram.y

## Purpose
`parse-gram.y` is the source grammar for parsing Bison input files. It defines the declarations section, grammar rules section, epilogue handling, semantic actions for directives like `%define` and `%start`, and the helper code used to interpret strings, code blocks, and diagnostics.

## Important APIs/Data Structures
- `%define api.prefix {gram_}` and related directives configure the generated parser API (`gram_parse`, `GRAM_STYPE`, `GRAM_LTYPE`).
- `%code provides` exports `parser_init()` and `parser_free()`.
- The grammar uses shared front-end state:
  - `current_prec`, `current_class` for symbol declaration context,
  - `current_lhs_symbol`, `current_lhs_loc`, `current_lhs_named_ref` for factored rule parsing.
- Semantic-value categories are carefully typed:
  - `symbol *`, `symbol_list *`, `named_ref *`, `uniqstr`, `value_type`, `param_type`, `assoc`, and code-string pointers.
- Helper routines define the behavior behind actions: `add_param`, `translate_code`, `handle_*` directive handlers, `gram_error`, `current_lhs`, and `unquote`.

## Control Flow
- The top-level grammar is `input: prologue_declarations "%%" grammar epilogue.opt`.
- Declaration parsing before the first `%%` handles:
  - `%define`, `%header`, `%require`, `%language`, `%skeleton`, `%param`, `%union`,
  - symbol/type/precedence declarations,
  - raw `%{...%}` prologues and `%code` blocks.
- Grammar-body parsing supports both productions and declaration statements inside the grammar section.
- Rule parsing is stateful:
  - `rules` captures the active LHS via `current_lhs`,
  - each `rhs` begins with `grammar_current_rule_begin`,
  - appended symbols/actions/predicates/directives update the in-progress rule,
  - `grammar_current_rule_end` closes each alternative.
- Error reporting is customized through `yyreport_syntax_error()` so diagnostics list unexpected/expected grammar tokens with precise locations.
- The trailing C epilogue provides the non-generated helper implementation that the generated parser embeds.

## Dependencies
- Semantic actions are tightly coupled to `reader.h`, `gram.h`, `symtab.h`, `named-ref.h`, `scan-gram.h`, `scan-code.h`, `files.h`, `conflicts.h`, `complain.h`, `getargs.h`, and `strversion.h`.
- `%define`-backed configuration writes through `muscle-tab` APIs.
- Code fragments are normalized through `code_props_*` helpers before later grammar conversion.

## Integration Points
- Generates `parse-gram.c` and `parse-gram.h`; these are the artifacts actually compiled and included elsewhere.
- Drives `reader.c` through its rule-building callbacks, so this file is the semantic front-end for grammar ingestion.
- Scanner token names and semantic payloads must stay synchronized with `scan-gram`.
- Command-line options and output settings are influenced through grammar directives handled here.

## Risks
- The grammar contains both syntax and policy. Changes can alter accepted syntax, diagnostics, `%define` semantics, and downstream IR simultaneously.
- Many actions mutate process-global state; ordering matters, especially for duplicate/deprecated directive checks.
- String/code ownership is subtle: actions frequently consume scanner-returned buffers and transfer them into muscle tables or code property structures.
- Since `parse-gram.c` is generated from this source, build workflows must regenerate artifacts after any edit.

## Test/Build Signals
- The file declares `%expect 0`, so new parser conflicts are a concrete regression signal during regeneration.
- Successful regeneration should update `parse-gram.c` and `parse-gram.h`.
- End-to-end parsing tests on representative `.y` inputs validate declaration handling, grammar construction, location reporting, and directive compatibility checks.
- `parse.trace` and custom pre/post printers provide a useful debugging hook for grammar parse traces when investigating failures.
