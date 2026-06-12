# Research: sources/ccache/src/ccache/config.hpp

## Purpose
`config.hpp` declares the `Config` class and the `CompilerType` enum that represent ccache’s runtime configuration surface. It exposes getters, selected setters, config-loading APIs, persistence helpers, and metadata traversal needed by the executable, storage, and management layers.

## Important APIs/data structures
- `enum class CompilerType { auto_guess, clang, clang_cl, gcc, icl, icx, icx_cl, msvc, nvcc, other };`
- `std::string compiler_type_to_string(CompilerType compiler_type);`
- `class Config` with:
  - bulk load/update APIs: `read`, `update_from_file`, `update_from_map`, `update_from_environment`;
  - persistence/introspection APIs: `get_string_value`, `visit_items`, `set_value_in_file`;
  - path helpers: `config_path`, `dir_config_path`, `system_config_path`, `default_temporary_dir`, `get_xdg_runtime_tmp_dir`;
  - convenience predicates: `is_compiler_group_clang`, `is_compiler_group_msvc`;
  - many typed getters and selected setters for supported config items.
- Internal state includes current values, origin tracking, explicit temporary-dir flag, and size-prefix preference.

## Control flow
- The header itself is declarative, but it defines the public contract for the configuration lifecycle:
  - initialize defaults in member declarations;
  - call `read()` to populate from layered sources;
  - inspect or mutate values through typed accessors;
  - optionally serialize updates with `set_value_in_file`.
- Private helpers `set_item` and `find_directory_config` show that value parsing and directory discovery are implementation details, not external responsibilities.

## Dependencies
- Includes sloppiness types, args response-file format types, path/string/noncopyable utilities, and POSIX `mode_t`.
- Uses standard containers, filesystem paths, strings, function callbacks, and optionals.

## Integration points
- `Context` owns a `Config` instance directly.
- `ccache.cpp` relies on `CompilerType` and numerous getters to drive cache behavior.
- Admin/config-management commands use `visit_items`, `get_string_value`, and `set_value_in_file`.
- Build and storage code use `cache_dir`, `temporary_dir`, remote storage, compression, and namespace settings from this interface.

## Risks
- The class exposes a broad mutable surface, so invariants depend on implementation discipline in `config.cpp`.
- Defaults embedded in member declarations are semantically important; changing them changes runtime behavior even if parsing code stays constant.
- `CompilerType::auto_guess` is both a real config value and a sentinel for later detection, so callers must avoid assuming it survives initialization.

## Test/build signals
- The large typed API surface suggests high-value unit tests around getters, setters, and group predicates.
- Since this header is included widely, build failures from signature changes will be immediate, but behavioral regressions require targeted config tests.
