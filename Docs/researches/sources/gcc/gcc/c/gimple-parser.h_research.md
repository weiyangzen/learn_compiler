# Research: sources/gcc/gcc/c/gimple-parser.h

## Purpose

`gimple-parser.h` is the public declaration surface for the C front end's GIMPLE parser. It exposes the functions that let other C frontend code parse a function body written in `__GIMPLE` form and parse the optional `__GIMPLE(...)` or `__RTL(...)` pass-list metadata that accompanies such declarations.

## Important APIs and Data Structures

- `c_parser_parse_gimple_body(c_parser *, char *, enum c_declspec_il, profile_count)`: entry point for parsing a GIMPLE body associated with the current function declaration.
- `c_parser_gimple_or_rtl_pass_list(c_parser *, c_declspecs *)`: parses annotation syntax such as `startwith("pass")`, IL level selectors, and optional profile-count metadata into declaration specs.
- Include guard `GCC_GIMPLE_PARSER_H`: ensures the declarations are stable and idempotent across frontend translation units.

The header itself defines no new structs or classes; it relies on types declared elsewhere, especially `c_parser`, `c_declspecs`, `enum c_declspec_il`, and `profile_count`.

## Control Flow

The header contains no executable logic. Its control-flow role is contractual:

1. Frontend code includes the header.
2. Callers invoke `c_parser_gimple_or_rtl_pass_list` while parsing declaration specifiers that accept `__GIMPLE` or `__RTL` annotations.
3. Callers invoke `c_parser_parse_gimple_body` when a function body must be parsed as GIMPLE rather than ordinary C syntax.

Because the file is declaration-only, all real parsing control flow lives in `gimple-parser.cc`.

## Dependencies

This header depends implicitly on prior visibility of several GCC frontend types:

- `c_parser`
- `c_declspecs`
- `enum c_declspec_il`
- `profile_count`

It intentionally avoids including the heavy headers that define those types, which keeps dependency direction lightweight but requires includers to establish the type context first.

## Integration Points

- Included by C frontend parsing code that needs to recognize or consume `__GIMPLE` / `__RTL` syntax.
- Bridges declaration parsing and function-body parsing to the implementation in `gimple-parser.cc`.
- Serves as the stable interface boundary between generic C parser code and the specialized GIMPLE parser implementation.

## Risks

- Because the header forward-declares nothing itself, include ordering matters; if a caller includes it before the necessary parser and declspec type definitions, compilation will fail.
- The function signatures expose internal frontend representation choices directly (`c_parser *`, `c_declspecs *`, `profile_count`), so interface churn in those subsystems propagates here.
- There is no inline documentation in the header about ownership or mutation behavior of the arguments, so callers must rely on implementation knowledge.

## Test/Build Signals

- Successful compilation of translation units that include this header is the primary build signal, especially with varying include orders.
- Functional parser tests for `__GIMPLE` and `__RTL` declarations exercise these declarations indirectly by proving callers can link against the implementation in `gimple-parser.cc`.
- Signature mismatches between declaration and implementation would surface as compile or link errors, making ordinary frontend builds a useful integrity check.
