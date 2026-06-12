# Research: sources/gcc/gcc/rust/util/rust-abi.cc

## Purpose
This file implements string-to-enum and enum-to-string conversion for Rust ABI names used by the frontend when processing `extern` and ABI-sensitive items.

## Important APIs/data structures
- `Rust::ABI get_abi_from_string(const std::string &abi)`.
- `std::string get_string_from_abi(Rust::ABI abi)`.
- The implementation uses the `Rust::ABI` enum declared in `rust-abi.h`.

## Control flow
- `get_abi_from_string` is a linear `if`/`else if` chain over known ABI spellings such as `"rust"`, `"rust-call"`, `"rust-intrinsic"`, `"C"`, `"cdecl"`, `"stdcall"`, `"fastcall"`, `"sysv64"`, and `"win64"`.
- Unrecognized strings fall back to `Rust::ABI::UNKNOWN`.
- `get_string_from_abi` is a `switch` over enum values that maps known variants back to canonical spellings and returns `"unknown"` for `UNKNOWN` and for any unexpected control path.

## Dependencies
- Includes only `rust-abi.h`.
- Depends on the frontend-wide string typedefs and standard headers pulled through `rust-system.h` transitively from the header.

## Integration points
- Consumed wherever ABI attributes or `extern "abi"` declarations must be normalized into internal enums.
- Pairs with `rust-abi.h` as the canonical conversion layer, preventing ABI spellings from being hard-coded across the compiler.

## Risks
- The parser is strict and case-sensitive except for the explicit `"Rust"` alias; unsupported or newer ABI names silently map to `UNKNOWN`.
- The implementation hard-codes the accepted ABI set, so frontend support must be updated manually when Rust or target support evolves.

## Test/build signals
- No selftests appear in this file.
- The functions are small and deterministic, so build confidence mainly comes from compile-time use in ABI-handling code paths and from any parser/typechecking tests that exercise `extern` declarations.
