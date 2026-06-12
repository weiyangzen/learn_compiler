# Research: sources/ccache/src/ccache/compopt.hpp

## Purpose
`compopt.hpp` exposes the option-classification query API that lets other ccache components reason about compiler flags without knowing the underlying static table layout.

## Important APIs/data structures
- `compopt_short(bool (*fn)(std::string_view option), std::string_view option);` is declared here but implemented elsewhere in the project.
- Query predicates:
  - `compopt_affects_cpp_output`
  - `compopt_affects_compiler_output`
  - `compopt_too_hard`
  - `compopt_too_hard_for_direct_mode`
  - `compopt_takes_path`
  - `compopt_takes_arg`
  - `compopt_takes_concat_arg`
  - `compopt_prefix_affects_cpp_output`
  - `compopt_prefix_affects_compiler_output`
  - `compopt_prefix_takes_path`

## Control flow
- The header is declaration-only. Callers use these predicates while walking argv to determine hashing and support behavior.
- `compopt_prefix_takes_path` returns an `optional<string_view>` payload, allowing callers to both detect the option class and extract the attached path suffix.

## Dependencies
- Uses standard `optional` and `string_view`.
- Carries no heavy includes, making it easy to include in argument-processing code.

## Integration points
- Primary consumer is `ccache.cpp`, especially the `hash_argument` logic.
- Other parser modules can reuse the same predicates to stay aligned with cache-key semantics and unsupported-option handling.

## Risks
- This API abstracts a large amount of policy behind simple bool-returning functions, so callers may over-assume exact semantics if the underlying table evolves.
- The declared but not locally implemented `compopt_short` means consumers must link against the correct translation unit set.

## Test/build signals
- The narrow predicate interface is easy to unit test exhaustively for representative flags.
- Any signature or semantic drift here impacts cache hashing behavior broadly across compiler families.
