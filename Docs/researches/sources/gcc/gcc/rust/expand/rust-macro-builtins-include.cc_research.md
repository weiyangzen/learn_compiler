# Research: sources/gcc/gcc/rust/expand/rust-macro-builtins-include.cc

## Purpose
Implements file-based builtin macros: `include_bytes!`, `include_str!`, and `include!`.

## Important APIs/Data Structures
- `MacroBuiltin::include_bytes_handler(...)`: reads a file and expands to `&[u8; N]`-like AST.
- `MacroBuiltin::include_str_handler(...)`: reads a file, validates UTF-8, and expands to `&'static str`.
- `MacroBuiltin::include_handler(...)`: parses a Rust file or expression from disk and splices its AST at the invocation site.
- Shared helpers: `parse_single_string_literal`, `source_relative_path`, `load_file_bytes`, `Session::include_extra_file`.

## Control Flow
All three handlers first parse one string-literal argument, with eager macro reinvocation support when the argument itself is a macro. `include_bytes!` reads raw bytes and constructs a borrowed array literal plus matching tokens. `include_str!` reads bytes, performs manual UTF-8 validation, and returns a string literal fragment. `include!` resolves the target path through the session, lexes and parses the target file either as items (when semicoloned) or as an expression, emits any parser errors with an additional “included from here” note, then returns the parsed nodes as a fragment.

## Dependencies
- `rust-ast-fragment.h`, `rust-common.h`, `rust-macro-builtins.h`, `rust-macro-builtins-helpers.h`, `rust-session-manager.h`, `optional.h`.
- Uses the normal `Lexer`/`Parser<Lexer>` for the included file path, not `MacroInvocLexer`.

## Integration Points
- Registered in `rust-macro-builtins.cc` as builtin transcribers.
- `include!` is one of the few builtin macros that can splice full parsed items directly into the AST.

## Risks
- `include_str!` performs hand-rolled UTF-8 validation instead of reusing a shared validator.
- `include!` returns an empty token vector for parsed file contents, and a FIXME notes uncertainty about whether that is sufficient for mixed eager-expansion cases.
- Parsing behavior depends on semicolon context, so incorrect invocation classification would yield the wrong parse mode.

## Test/Build Signals
- Emits hard diagnostics for unreadable files and invalid UTF-8.
- Included-file parser errors are re-emitted and annotated with “included from here”.
- Successful `include!` expansion produces parsed AST nodes rather than token-only fragments, which is a strong integration signal.
