# Research: sources/gcc/gcc/rust/expand/rust-macro-builtins-helpers.cc

## Purpose
Implements shared utilities used by multiple builtin macro transcribers: eager-invocation plumbing, token helpers, single-string parsing, argument expansion, path resolution, and file loading.

## Important APIs/Data Structures
- `make_macro_path_str(BuiltinMacro)`: reverse lookup from builtin enum to macro name.
- `check_for_eager_invocations(...)`: extracts nested `MacroInvocation` expressions that still need eager expansion.
- `make_token`, `make_string`: shorthand AST/token constructors.
- `make_eager_builtin_invocation(...)`: rebuilds a builtin macro invocation fragment with pending nested invocations preserved.
- `macro_end_token(...)`: computes the expected closing delimiter and consumes the opening one.
- `try_extract_string_literal_from_fragment(...)`: validates expanded expr fragments as string literals.
- `try_expand_many_expr(...)`: parses a comma-separated expression list from a macro token tree.
- `parse_single_string_literal(...)`: common parser for macros that take exactly one string argument, with eager macro support.
- `source_relative_path(...)` and `load_file_bytes(...)`: file-system helpers.

## Control Flow
Most builtin macros first establish the delimiter with `macro_end_token`, parse or eagerly preserve expressions, and then validate literal requirements using `try_extract_string_literal_from_fragment` or `parse_single_string_literal`. File-based macros then call `source_relative_path` and `load_file_bytes`. If nested eager macros remain unresolved, `make_eager_builtin_invocation` rebuilds the original builtin invocation as a new fragment so expansion can continue later.

## Dependencies
- `rust-macro-builtins-helpers.h`.
- AST, lexer, parser, token, cfg-strip, and diagnostics infrastructure indirectly included through the header.

## Integration Points
- Used across `include_*`, `compile_error!`, `concat!`, `env!`, `option_env!`, `format_args!`, `asm!`, and others in this subset.
- Provides the common “one string literal argument” and “comma-separated expr list” behavior that keeps builtin handlers consistent.

## Risks
- Several comments acknowledge design debt: eager invocation reconstruction, parser error emission inside helpers, and platform-specific file I/O.
- `load_file_bytes` uses `fseek`/`ftell` with `long`, which can be fragile for very large files or unusual platforms.
- `parse_single_string_literal` mixes parsing and diagnostics, making it harder for callers to recover uniformly.

## Test/Build Signals
- Strong diagnostics exist for malformed arguments and unreadable files.
- Returning rebuilt builtin invocations is a key signal for eager-expansion support.
- `rust_assert` guards reverse lookups and parser assumptions, exposing contract violations quickly.
