# Research: sources/gcc/gcc/rust/expand/rust-macro-builtins-helpers.h

## Purpose
Declares reusable helper functions for builtin macro parsing, eager expansion, token construction, and file loading.

## Important APIs/Data Structures
- `make_macro_path_str`, `check_for_eager_invocations`, `make_token`, `make_string`.
- `make_eager_builtin_invocation`.
- `macro_end_token`.
- `try_extract_string_literal_from_fragment`, `try_expand_many_expr`, `parse_single_string_literal`.
- `source_relative_path`, `load_file_bytes`.

## Control Flow
The interface suggests a consistent builtin-macro workflow: identify delimiters, parse/expand argument expressions, reconstruct eager invocations when necessary, validate literals, and optionally resolve/read files.

## Dependencies
- `rust-ast-fragment.h`, `rust-ast.h`, `rust-cfg-strip.h`, `rust-diagnostics.h`, `rust-expr.h`, `rust-lex.h`, `rust-macro-builtins.h`, `rust-macro-invoc-lexer.h`, `rust-macro.h`, `rust-parse.h`, `rust-system.h`, `rust-token.h`.

## Integration Points
- Shared by nearly every builtin macro implementation in this directory.
- Provides the common contract between `MacroBuiltin` transcribers and the lower-level parser/token infrastructure.

## Risks
- The header aggregates many unrelated concerns, from token creation to file I/O, which increases coupling.
- Comments already flag uncertainty around eager invocation reconstruction and platform-specific file loading.

## Test/Build Signals
No direct tests. Reliability is inferred from the behavior of higher-level builtin macros that use these helpers and from emitted diagnostics when argument validation fails.
