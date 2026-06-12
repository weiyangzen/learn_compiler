# Research: sources/ccache/src/ccache/argprocessing.hpp

## Purpose
This header defines the public interface for compiler argument normalization and classification in ccache.

## Important APIs/Data Structures
- `ProcessArgsResult`, carrying:
  - `preprocessor_args`
  - `compiler_args`
  - `extra_args_to_hash`
  - `native_args`
  - `hash_actual_cwd`
- API functions:
  - `tl::expected<ProcessArgsResult, core::Statistic> process_args(Context& ctx)`
  - `bool is_precompiled_header(const std::filesystem::path& path)`
  - `bool option_should_be_ignored(const std::string&, const std::vector<std::string>&)`

## Control Flow
The header itself has no runtime flow, but it defines the result contract for `process_args`: successful calls return a partitioned view of arguments for preprocessing, compilation, and hashing; failures return a `core::Statistic` enum explaining why caching should not proceed.

## Dependencies
It depends on `ccache/core/statistic.hpp`, `ccache/util/args.hpp`, and `tl::expected`, plus a forward-declared `Context`.

## Integration Points
- Implemented by `argprocessing.cpp`.
- Consumed by higher-level ccache execution logic that needs to decide whether and how a compile command can be cached.

## Risks
The API exposes subtle distinctions between argument classes, so callers must preserve their semantics. Returning `Statistic` as an error channel also couples the interface directly to ccache’s metrics taxonomy.

## Test/Build Signals
Compilation against this header and successful downstream use of the `ProcessArgsResult` fields are the main signals. Behavioral validation happens through unit/integration tests of argument processing.
