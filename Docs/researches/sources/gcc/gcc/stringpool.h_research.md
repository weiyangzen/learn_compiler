# Research: sources/gcc/gcc/stringpool.h

## Purpose
`stringpool.h` exposes the public identifier interning interface for GCC. It gives clients a canonical way to retrieve or probe `IDENTIFIER_NODE`s by string spelling while hiding the underlying hash-table implementation.

## Important APIs/Data Structures
- `get_identifier(const char *)` returns the unique `IDENTIFIER_NODE` for a null-terminated string, creating it if necessary.
- `maybe_get_identifier(const char *)` probes without creating a new node and returns `NULL_TREE` on miss.
- `get_identifier_with_length(const char *, size_t)` avoids recomputing string length when the caller already knows it.
- The macro redefinition of `get_identifier(str)` uses `__builtin_constant_p` to route constant strings to `get_identifier_with_length`, reducing repeated `strlen` work.

## Control Flow
- The header is declarative, but its macro indicates the common fast path: compile-time-constant spellings are looked up with an explicit length, while dynamic strings use the normal function call.
- Callers either request canonical creation (`get_identifier`) or a non-creating lookup (`maybe_get_identifier`) depending on whether identity creation is acceptable.

## Dependencies
- Requires GCC `tree` type definitions from the including context.
- The macro depends on GCC builtins and `strlen`.

## Integration Points
- Widely used by frontends, builtin setup, attribute parsing, and internal name synthesis.
- The constant-string macro optimization makes it suitable for hot identifier creation sites such as keyword and builtin initialization.

## Risks
- The macro undef/redef behavior means includers must be careful about taking function addresses or relying on exact overload-like behavior in C++ contexts.
- Because the API returns canonical global nodes, callers must not assume they own or can mutate the returned identifier independently.

## Test/Build Signals
- Compile-time use across the compiler makes ABI/signature drift obvious.
- Runtime regressions appear as identifier duplication or failed name interning, which bootstrap and parser-heavy tests would detect quickly.
