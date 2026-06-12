# Research: sources/gcc/gcc/c-family/c-indentation.h

## Purpose

This header defines the shared token metadata contract used by GCC's misleading-indentation warning code. It gives the C and C++ front ends a common way to extract just the location, token kind, and keyword identity needed by `c-indentation.cc`.

## Important APIs/data structures

- `struct token_indent_info`: compact record holding `location_t location`, `cpp_ttype type`, and `rid keyword`.
- `template <typename T> get_token_indent_info(const T *token)`: generic extractor for token objects that expose `location`, `type`, and `keyword` fields.
- `warn_for_misleading_indentation(...)`: declared warning entry point implemented in `c-indentation.cc`.
- `guard_tinfo_to_string(enum rid)`: declared helper for formatting guard keywords in diagnostics.

## Control flow

This header contains no runtime logic beyond the tiny `get_token_indent_info` inline helper. The expected flow is:

1. A parser has either a `c_token` or `cp_token`.
2. It calls `get_token_indent_info` to strip the token down to indentation-relevant metadata.
3. It passes guard/body/follower triples to `warn_for_misleading_indentation`.
4. Diagnostic formatting may use `guard_tinfo_to_string`.

That design keeps the warning implementation independent from the full token types owned by individual front ends.

## Dependencies

- GCC core types for `location_t`.
- Libcpp token kind enum `cpp_ttype`.
- Reserved-identifier enum `rid`.
- Token layouts in the caller's front end: the template assumes `T` has `location`, `type`, and `keyword` members with compatible meanings.

## Integration points

- Included by C-family parser code that wants to invoke misleading-indentation diagnostics.
- Bridges otherwise separate token implementations in the C and C++ front ends through the templated extractor.
- Couples directly to the implementation file `c-indentation.cc`, which consumes the packed metadata.

## Risks

- The template is structurally typed: any token passed in must match the expected field names and semantics, or compilation will fail.
- `type` and `keyword` are stored in 8-bit enum bitfields, so the design assumes the relevant enumerators remain representable in that width.
- The header does not validate whether a token actually represents a guard/body/follower role; callers must provide semantically correct triples.

## Test/build signals

- There are no header-local tests.
- Build success across both C and C++ front ends is the primary signal, because template misuse or enum-width incompatibility would surface at compile time.
- Behavioral validation is indirect through `c-indentation.cc` selftests and GCC warning tests that exercise the declared APIs.
