# Research: sources/bison/data/skeletons/c.m4

## Purpose
`c.m4` is Bison's primary C-language skeleton support library. It translates grammar metadata and `%define` configuration into C declarations, portability shims, token/symbol enums, semantic-value handling, user-action wrappers, and debugging/location support used by `yacc.c` and `glr.c`.

## Important APIs/Data Structures
- Preprocessor helpers: `b4_tocpp`, `b4_cpp_guard`, `b4_cpp_guard_open`, and `b4_cpp_guard_close`.
- Parser identity and interface helpers: `b4_identification`, `b4_api_prefix`, `b4_yylex_formals`, `b4_yylex`, `b4_user_formals`, and `b4_parse_param_for`.
- Portability/type infrastructure: `b4_c99_int_type_define`, `b4_sizes_types_define`, `b4_attribute_define`, `b4_cast_define`, and `b4_null_define`.
- Token/symbol emitters: `b4_token_enums_defines`, `b4_declare_symbol_enum`, and `b4_symbol_translate`.
- User-action and debug helpers: `b4_case`, `b4_predicate_case`, `b4_yydestruct_define`, and `b4_yy_symbol_print_define`.
- Semantic type setup: `b4_value_type_setup`, `b4_value_type_define`, `b4_location_type_define`, `b4_declare_yylstype`, `b4_YYDEBUG_define`, `b4_yylloc_default_define`, and `b4_yylocation_print_define`.

## Control Flow
- The file starts by including `c-like.m4`, then establishes C-specific naming, header-guard, and identification conventions.
- It defines the pure/impure parser call interface, including how `yylex`, parse parameters, semantic values, and locations are threaded through generated C code.
- A large portability block emits integer, size, attribute, cast, and null-pointer helpers so generated parsers compile across old and modern C/C++ toolchains.
- Mid-file sections generate token and symbol enums, C function declarations, and user-action wrappers for destructors, printers, and predicates.
- Later sections decide how `api.value.type` should behave: infer defaults, synthesize unions when `%union` or typed symbols are used, reject unsupported variants by default, and emit `YYSTYPE`/`YYLTYPE` declarations.
- The tail end defines debug macros, location printers, and default location initialization used by runtime skeletons.

## Dependencies
- `c-like.m4` for shared comment and semantic-binding helpers.
- `bison.m4` for `%define` processing, symbol iteration, and grammar metadata.
- Consumer skeletons such as `yacc.c` and `glr.c` that embed the generated declarations and runtime helpers.
- C library headers that generated code may include through portability macros.

## Integration Points
- This file is the central support layer for both deterministic and GLR C skeletons.
- `c++.m4` reuses substantial pieces of it, which makes `c.m4` part of the C++ generation stack as well.
- Generated `YYSTYPE`, `YYLTYPE`, debug, and token definitions are public ABI surfaces for parsers and scanners.
- User-defined `%printer`, `%destructor`, `%union`, `%locations`, and parse parameters all flow through this file.

## Risks
- It has many compile-mode branches, so behavior changes depend on a cross-product of `%define` values, parser style, and host compiler capabilities.
- The automatic `api.value.type` inference is convenient but easy to break when changing tagged-symbol or `%union` semantics.
- Variant support intentionally fails here unless another skeleton specializes it, which makes extension points safety-critical.
- Public macro names and typedefs create compatibility pressure for downstream scanners and applications.

## Test/Build Signals
- Any generated C parser exercises this file heavily.
- Tests covering `%union`, typed symbols, `%locations`, `%destructor`, `%printer`, debug traces, and pure vs impure parsers are especially sensitive.
- Cross-compiler builds are a key signal because much of this file exists to smooth over portability differences.
