# Research: sources/gcc/gcc/rust/parse/rust-parse.h

## Purpose
This header is the main public interface for the gccrs parser. It declares the templated `Parser<ManagedTokenSource>` that turns lexer tokens into Rust AST nodes, tracks parse errors and feature-gating errors, and exposes crate-level entry points such as `parse_items()` and `parse_crate()`.

## Important APIs/Data Structures
- `binding_powers`: Pratt-parser precedence table for postfix, unary, binary, range, assignment, and jump-like expressions.
- `ExprOrStmt`: small wrapper used when the parser must delay the expression-vs-statement decision at block tails.
- `ParseRestrictions`: disambiguation flags for contexts such as struct expressions, statement parsing, semicolon consumption, and null expressions.
- `Parser<ManagedTokenSource>`: owns the token source reference, error tables, inline module stack, and the full family of `parse_*` entry points.
- Helper APIs near the end of the file: `extract_module_path(...)` and `is_match_compatible(...)`.

## Control Flow
Parsing starts from `parse_crate()` or `parse_items()`, which pull tokens from `lexer`. Expressions are parsed with Pratt-style routines driven by `left_binding_power(...)` and the large set of `parse_*_expr` nud/led helpers. Item, statement, type, pattern, macro, and attribute parsing are split into specialized helpers, while error recovery uses `skip_after_*` routines and accumulates failures in `error_table` instead of immediately aborting.

## Dependencies
The header depends on Rust AST definitions (`rust-ast.h`, `rust-ast-full.h`, `rust-item.h`), lexical/token APIs (`rust-lex.h`), parse diagnostics and helper types (`rust-diagnostics.h`, `rust-parse-error.h`, `rust-parse-utils.h`), feature gating support (`rust-feature.h`, `rust-feature-store.h`), and `tl::expected` from `expected.h`.

## Integration Points
This parser sits between the managed token source and all later front-end passes. It constructs the AST consumed by resolution, macro expansion, and later HIR/type-checking steps. `InlineModuleStackScope` and `extract_module_path(...)` also tie parsing to module file discovery.

## Risks
The class is monolithic and heavily overloaded, so grammar changes can have broad blast radius. Many ambiguous Rust forms are controlled by boolean restrictions rather than stronger types, which raises the risk of context-sensitive regressions. Because the parser is declared in a header and templated over token source, compile time and ODR mistakes are also practical maintenance concerns.

## Test/Build Signals
A paired implementation file exists (`rust-parse.cc`), so this header is part declaration surface and part template body. The file exposes explicit error collection APIs (`has_errors()`, `get_errors()`, feature-gate storage) but contains no local self-tests or compile-time assertions beyond normal typing, so parser confidence depends on external parser tests and full compiler builds.
