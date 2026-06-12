# Research: sources/bison/data/skeletons/c++.m4

## Purpose
`c++.m4` implements the language-specific code-generation layer for Bison's C++ parsers. It extends the generic C skeleton machinery with C++ namespaces, class-based APIs, move/copy semantics, typed symbols, and C++-specific portability definitions.

## Important APIs/Data Structures
- Portability and syntax helpers: `b4_comment`, `b4_inline`, and `b4_cxx_portability`.
- Namespace plumbing: `b4_namespace_ref`, `b4_namespace_open`, and `b4_namespace_close`.
- Public parser types: `b4_value_type_declare`, `b4_public_types_declare`, `b4_symbol_type_define`, and `b4_public_types_define`.
- Token and symbol metadata emitters: `b4_token_enums`, `b4_declare_symbol_enum`, and `b4_yytranslate_define`.
- Semantic and location accessors: `b4_lhs_value`, `b4_rhs_value`, `b4_lhs_location`, and `b4_rhs_location`.
- Parse-parameter macros: `b4_parse_param_decl`, `b4_parse_param_cons`, and `b4_parse_param_vars`.
- Location defaulting: `b4_yylloc_default_define`.

## Control Flow
- The file first rejects named `%union` in C++ mode, sets a default symbol prefix, and includes `c.m4` to reuse common token/type/runtime helpers.
- It installs C++-specific defaults such as parser class name, namespace, filename type, and location-comparison behavior.
- Namespace validation then rejects empty or malformed namespace references before code generation proceeds.
- The main body declares public C++ API types: exception type, token/symbol enums, `basic_symbol`, `by_kind`, and `symbol_type`.
- A later section emits out-of-class implementations for constructors, moves, assignments, type translation, and location defaults.
- Final checks reject incompatible option combinations, notably token constructors without variant-based semantic storage.

## Dependencies
- `c.m4` for shared token/type/runtime abstractions.
- `bison.m4` configuration and validation macros.
- Optional location and variant support supplied by other C++ skeleton components.
- Grammar metadata such as symbol types, token codes, and `%define` values.

## Integration Points
- Consumed by concrete C++ parser skeletons such as `lalr1.cc` and `glr.cc`.
- Bridges Bison grammar metadata into the user-facing parser class API.
- Shares semantic-value setup with C skeletons while remapping it into C++ classes and exceptions.
- Namespace generation and public type declarations directly affect installed headers when `--header` is used.

## Risks
- Namespace validation is regex-driven and easy to desynchronize from what later generated code actually expects.
- Copy/move/value-destruction logic is dense and depends on whether semantic values are plain, union-based, or variant-based.
- Backward-compatibility aliases increase surface area and can preserve old behavior longer than intended.
- The file inherits C-layer assumptions from `c.m4`, so subtle C portability changes can leak into generated C++ APIs.

## Test/Build Signals
- C++ parser tests, especially those covering `%define api.namespace`, `%define api.value.type`, locations, and token constructors, are direct coverage.
- `configure.ac` conditionals for supported C++ standards determine which generated constructs are actually exercised by CI.
- Debug builds that invoke symbol-printing and type translation are strong runtime signals for this file.
