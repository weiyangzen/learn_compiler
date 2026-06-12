# Research: sources/gcc/gcc/rust/expand/rust-macro-builtins-utility.cc

## Purpose
Implements the remaining utility-style builtin macros in this subset: `compile_error!`, `concat!`, `env!`, `option_env!`, `cfg!`, and `stringify!`.

## Important APIs/Data Structures
- `compile_error_handler`: parses one string literal and emits a compile-time error.
- `concat_handler`: eagerly expands argument expressions, requires literals, concatenates them into one string literal.
- `env_handler`: reads an environment variable with optional custom error text.
- `option_env_handler`: reads an environment variable and wraps the result in `Option`.
- `cfg_handler`: parses meta items and evaluates a cfg predicate against the current session.
- `stringify_handler`: converts raw token text from the invocation into a string literal.
- Shared helpers: `try_expand_many_expr`, `check_for_eager_invocations`, `try_extract_string_literal_from_fragment`, `make_eager_builtin_invocation`.

## Control Flow
Each handler follows a common pattern: lex the invocation, determine the closing delimiter, parse or eagerly preserve arguments, validate argument count and literal types, and then build the returned fragment. `concat!`, `env!`, and `option_env!` support eager reinvocation when nested macros remain unresolved. `cfg!` lazily parses the token tree into meta items if needed, then calls `check_cfg_predicate(Session::get_instance())`. `stringify!` does not parse AST at all; it directly traverses the token stream between delimiters and rebuilds a space-normalized string.

## Dependencies
- `rust-fmt.h`, `rust-ast-builder.h`, `rust-macro-builtins.h`, `rust-macro-builtins-helpers.h`, `rust-session-manager.h`.

## Integration Points
- Registered as builtin transcribers in `rust-macro-builtins.cc`.
- `cfg!` integrates with the same cfg predicate machinery used by cfg stripping and attributes.
- `env!`/`option_env!` depend on the host process environment at compile time.

## Risks
- `concat!` treats only literals as valid final values and rejects byte/byte-string literals explicitly.
- Environment-dependent macros make compilation non-hermetic.
- `cfg!` assumes exactly one meta item and returns an error fragment otherwise.
- Several local variables like token slices are computed but not used afterward, suggesting partially evolved eager-expansion logic.

## Test/Build Signals
- Strong diagnostics for malformed literal arguments and missing environment variables.
- `compile_error!` always produces a compile-time diagnostic and an error fragment.
- `cfg!` returns concrete `true`/`false` literal fragments, making its success path easy to validate.
