# Research: sources/bison/data/skeletons/java.m4

## Purpose
`java.m4` is the Java support library for Bison skeletons. It centralizes Java-specific code-generation macros: parser class declarations, table emitters, symbol enums, semantic-value casts, constructor parameter plumbing, translation helpers, and `%define` defaults. `lalr1.java` depends heavily on this file for nearly every emitted Java construct.

## Important APIs/Data Structures
- Formatting/helpers: `b4_list2`, `b4_percent_define_get3`, `b4_flag_value`, `b4_case`, `b4_predicate_case`, `b4_maybe_throws`.
- Parser declaration/config macros: `b4_parser_class_declaration`, `b4_parser_class`, `b4_api_prefix`, `b4_api_PREFIX`, `b4_yystype`, `b4_location_type`, `b4_position_type`.
- Java table emitters: `b4_typed_parser_table_define` and `b4_integral_parser_table_define`, which avoid JVM 64KB method limits by generating table-init helper methods.
- Symbol/token generation: `b4_token_enum`, `b4_token_enums`, `b4_symbol_kind`, `b4_symbol_enum`, `b4_declare_symbol_enum`.
- Semantic value access: `b4_symbol_value`, `b4_lhs_value`, `b4_rhs_data`, `b4_rhs_value`, `b4_lhs_location`, `b4_rhs_location`.
- Constructor parameter plumbing: `b4_lex_param_decl`, `b4_parse_param_decl`, `b4_lex_param_call`, `b4_parse_param_cons`, `b4_parse_param_vars`, plus helper list/decl/call macros.

## Control Flow
- The file starts by including `c-like.m4`, then layers Java-specific helpers on top of the generic C-like skeleton vocabulary.
- It defines rendering macros used later by `lalr1.java` to emit declarations, enums, parser tables, and semantic casts.
- Mid-file, it validates `%define` kinds and installs Java defaults for parser class name, value type, location/position types, prefix, and throw specifications.
- It then defines semantic value and location expansion rules that map Bison's `$n`, `$$`, and `@n` concepts to Java stack/value accessors.
- The final block handles constructor and member-variable expansion for lexer and parser parameters, so downstream skeletons can inject user-specified constructor signatures and stored fields without repeating boilerplate.

## Dependencies
- Requires generic bison macros from `c-like.m4` and the broader Bison skeleton environment: symbol metadata, `%define` accessors, token visibility predicates, translation toggles, and parser table data.
- Its output assumptions match `lalr1.java`'s runtime model: `YYStack`, `SymbolKind`, `Lexer`, array-backed tables, and Java object-typed semantic values.
- Depends on Java language constraints such as method-size limits, checked exceptions, and class/interface syntax.

## Integration Points
- `lalr1.java` includes this file first and uses its macros almost everywhere, from parser-class headers down to switch-case generation inside semantic actions.
- The generated `SymbolKind` enum and parser-table definitions become part of the emitted Java parser API.
- `%define` options such as `api.parser.class`, `api.value.type`, `api.package`, `api.prefix`, `lex_throws`, `throws`, `api.location.type`, and parse/lex parameters are normalized here before `lalr1.java` renders them.

## Risks
- This file is the contract layer between generic Bison metadata and Java code generation; a wrong macro here can cascade through every Java parser output.
- Semantic-value handling is intentionally cast-heavy (`Object` by default). Incorrect `b4_symbol_value` expansion can create hard-to-debug runtime `ClassCastException`s in generated parsers.
- The parameter-plumbing macros are quote-sensitive and list-sensitive; small m4 mistakes can break constructor signatures or member initialization in non-obvious ways.
- The JVM 64KB workaround is embedded in table-generation macros, so refactors that inline tables again could reintroduce large-method bytecode failures.

## Test/Build Signals
- Successful Java parser generation depends on this file even when `lalr1.java` itself is unchanged, so generated Java compile tests are a primary signal.
- Key coverage areas are custom parser class modifiers, alternate value/location/position types, lexer and parse parameters, token visibility, translated diagnostics, and large grammar tables.
- The `%define` kind checks provide early failure signals for deprecated or wrongly typed Java backend options.
