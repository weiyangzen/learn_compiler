# Research: sources/gcc/gcc/c-family/c-pragma.h

## Purpose

`c-pragma.h` is the shared interface for C-family pragma handling. It defines the built-in pragma ids and OpenMP/OpenACC clause ids, exposes the preprocessor instance and pragma registration APIs, and declares the lexer/dispatch hooks that each front end must implement or consume.

## Important APIs and Data Structures

- `enum pragma_kind`: numeric ids for built-in pragmas understood by C-family parsers, including OpenACC, OpenMP, GCC-specific, and externally registered pragmas via `PRAGMA_FIRST_EXTERNAL`.
- `enum pragma_omp_clause`: shared clause namespace for OpenMP and OpenACC parsing code, with some OpenACC entries deliberately aliased to OpenMP clause ids.
- `extern cpp_reader *parse_in`: globally shared libcpp reader used by pragma handlers and registration helpers.
- `pragma_handler_1arg`, `pragma_handler_2arg`, `gen_pragma_handler`, and `internal_pragma_handler`: abstraction layer allowing handlers with or without an attached `void *` payload, plus optional early handlers.
- Registration and dispatch entry points: `c_register_pragma`, `c_register_pragma_with_data`, `c_register_pragma_with_expansion*`, `c_register_pragma_with_early_handler`, `c_invoke_pragma_handler`, `c_invoke_early_pragma_handler`, `c_pp_invoke_early_pragma_handler`, and `c_reset_target_pragmas`.
- Front-end lexer hooks: `pragma_lex`, `pragma_lex_discard_to_eol`, and `c_lex_with_flags`.
- Shared pragma-side state such as `pragma_extern_prefix`.

## Control Flow

- This header does not implement runtime logic itself; it defines the contracts that `c-pragma.cc`, the C front end, and the C++ front end follow.
- Built-in pragma tokens are assigned stable ids from `enum pragma_kind`; external registrations append ids after `PRAGMA_FIRST_EXTERNAL`.
- Front ends lex pragma payloads through `pragma_lex`, while pragma registration APIs store handler pointers and optional early-handler pointers for later dispatch by libcpp-facing code.
- `c_lex_with_flags` flag definitions (`C_LEX_STRING_NO_TRANSLATE`, `C_LEX_STRING_NO_JOIN`) expose specialized string-tokenization modes used by some pragma consumers.

## Dependencies

- Includes `cpplib.h` for `enum cpp_ttype` and depends on `tree`-related types being visible from includers for several declarations.
- Acts as the common surface between libcpp-driven pragma dispatch and front-end parsing code in both C and C++.

## Integration Points

- `c-pragma.cc` is the primary implementation of the registration and dispatch functions declared here.
- Front ends that parse OpenMP/OpenACC clauses depend on the shared enum values in this header so they can exchange clause ids consistently.
- Any target-specific or plugin-defined pragma registration code includes this header to register handlers without pulling in all of libcpp internals.
- The preprocess-only path uses `c_pp_lookup_pragma` and `c_pp_invoke_early_pragma_handler` to convert pragma ids back into textual names or early side effects.

## Risks

- The numeric values in `enum pragma_kind` and `enum pragma_omp_clause` are shared contracts; reordering them can break downstream parser assumptions.
- `internal_pragma_handler` relies on the `extra_data` boolean to decide which union arm is valid. Mis-registration would produce type confusion at dispatch time.
- Early-handler support is optional and separate from normal handlers, so call sites must choose the correct registration form.
- Because the header exposes globals and function-pointer-based APIs, it is easy for different front ends to couple tightly to implementation details.

## Test/Build Signals

- The header has no runtime selftests.
- Its main build signal is successful compilation and linkage of all pragma users against the same declarations and enum ids.
- Functional testing happens indirectly through pragma parsing, clause parsing, and preprocess-only emission paths implemented elsewhere.
