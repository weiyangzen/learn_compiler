# Research: sources/ccache/src/ccache/util/expected.hpp

## Purpose
Provides convenience wrappers and macros around `tl::expected` for common ccache error-propagation patterns.

## Important APIs/data structures
Defines templates `value_or_throw`, `throw_on_error`, and macros `TRY` and `TRY_ASSIGN`.

## Control flow
The templates either extract successful values or throw a caller-selected exception type built from the error payload, optionally prefixing the message. `TRY` and `TRY_ASSIGN` implement early-return propagation of `tl::expected` errors without repetitive boilerplate.

## Dependencies
Depends on formatting utilities, a unique-name macro helper, `tl::expected`, and standard move/string-view utilities.

## Integration points
Used heavily across storage, config, and process code to keep error-handling concise and consistent. Exception-based callers and expected-based callers both rely on this header.

## Risks
The macros hide control flow, so misuse can surprise readers or interact poorly with variable scopes. `value_or_throw` assumes the target exception type accepts the error payload or formatted string.

## Test/build signals
The ubiquity of `TRY`/`TRY_ASSIGN` in the researched files makes this header central to code style and error propagation conventions. Stability here matters because small macro changes affect broad swaths of code.
