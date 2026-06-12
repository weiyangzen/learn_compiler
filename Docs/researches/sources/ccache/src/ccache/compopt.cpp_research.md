# Research: sources/ccache/src/ccache/compopt.cpp

## Purpose
`compopt.cpp` owns ccache’s static compiler-option classification table. It answers questions such as whether an option affects preprocessing, affects compilation only, takes a separate or concatenated argument, points to a path that may need rewriting, or is too hard for ccache to support safely.

## Important APIs/data structures
- Bitflag constants: `TOO_HARD`, `TOO_HARD_DIRECT`, `TAKES_ARG`, `TAKES_CONCAT_ARG`, `TAKES_PATH`, `AFFECTS_CPP`, `AFFECTS_COMP`.
- `struct CompOpt { std::string_view name; int type; };`
- `const CompOpt compopts[]`: sorted option classification table spanning GCC/Clang/MSVC/nvcc and related toolchains.
- Lookup helpers:
  - `find(std::string_view option)`
  - `find_prefix(std::string_view option)`
  - `compare_compopts(...)`
  - `compare_prefix_compopts(...)`
- Exported query functions declared in `compopt.hpp`.
- `compopt_verify_sortedness_and_flags()`: test-oriented integrity checker.

## Control flow
- The file defines a sorted static table, then uses `bsearch` for exact and prefix-based classification.
- Exact-match queries (`compopt_affects_cpp_output`, `compopt_too_hard`, `compopt_takes_arg`, etc.) resolve a `CompOpt` and check the relevant flag bit.
- Prefix queries (`compopt_prefix_affects_cpp_output`, `compopt_prefix_takes_path`, etc.) use `find_prefix` and additionally require `TAKES_CONCAT_ARG`.
- `compopt_verify_sortedness_and_flags` iterates the entire table to ensure lexicographic ordering and rejects the unsupported `TOO_HARD | TAKES_CONCAT_ARG` flag combination.

## Dependencies
- Includes `compopt.hpp` and `ccache/util/format.hpp`.
- Uses C library `bsearch`, standard `string_view`, and `std::size`.

## Integration points
- `ccache.cpp:hash_argument` is the main consumer. It uses these predicates to decide whether to skip, include, or specially process arguments while building cache keys.
- Argument-processing code elsewhere in ccache can reuse the same option taxonomy to stay consistent with cache hashing semantics.

## Risks
- The table is data-heavy and manually maintained. Sort order mistakes or wrong flags can cause subtle cache correctness bugs.
- New compiler options default to “unknown” behavior, which may be too permissive or too restrictive depending on the caller.
- Prefix matching relies on the table’s sorted order and the custom comparator, so accidental near-duplicate entries can be fragile.

## Test/build signals
- The explicit `compopt_verify_sortedness_and_flags` hook and comment about unit tests indicate dedicated regression coverage exists or is expected.
- The file’s primary build risk is semantic, not structural: it compiles easily but can silently misclassify options if not covered by tests.
