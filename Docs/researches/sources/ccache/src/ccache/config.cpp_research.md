# Research: sources/ccache/src/ccache/config.cpp

## Purpose
`config.cpp` implements ccache’s configuration system. It defines the supported configuration keys and environment aliases, parses values from system/cache/directory config files, environment variables, and command-line assignments, enforces precedence rules and directory-config safety policies, resolves default locations, and exposes string formatting/writing helpers for configuration inspection and mutation.

## Important APIs/data structures
- Static tables:
  - `k_config_key_table`: maps canonical config keys to `ConfigItem`, directory-config policy, and aliases.
  - `k_env_variable_table`: maps `CCACHE_*` suffixes to canonical config keys.
- Parsing/formatting helpers:
  - `parse_response_file_format`, `parse_bool`, `parse_compiler_type`, `parse_sloppiness`, `format_sloppiness`, `format_umask`, `response_file_format_to_string`.
  - `verify_absolute_path`, `parse_line`, `create_cmdline_settings_map`.
- Safety helpers:
  - `is_under_any_safe_dir`
  - `is_safe_compiler_check_value`
- Default path helpers:
  - `default_cache_dir`, `default_config_dir`, `home_directory`, `Config::get_xdg_runtime_tmp_dir`, `Config::default_temporary_dir`.
- Main `Config` methods:
  - `read`, `update_from_file`, `update_from_dir_config_file`, `update_from_map`, `update_from_environment`
  - `set_item`, `visit_items`, `get_string_value`, `set_value_in_file`
  - `find_directory_config`, `check_key_tables_consistency`

## Control flow
- `Config::read` is the central orchestrator:
  - builds a command-line settings map;
  - determines home/config/cache roots;
  - optionally honors `CCACHE_CONFIGPATH`;
  - loads system config, then cache-specific config;
  - resolves and loads directory config subject to ceiling dirs/markers and `safe_dirs`;
  - overlays environment variables;
  - overlays explicit command-line settings;
  - finalizes `cache_dir` if still unset.
- `update_from_file` and `update_from_dir_config_file` use `util::ConfigReader` to stream config items line by line and call `set_item`, wrapping errors with path and line information.
- `update_from_dir_config_file` adds extra policy enforcement:
  - unknown keys error out;
  - some keys are rejected in directory configs;
  - “unsafe” keys require the config file to live under configured `safe_dirs`, with a special narrower exception for non-command `compiler_check` values.
- `update_from_environment` scans `environ`, accepts known `CCACHE_` variables, handles `CCACHE_NO*` negation for booleans, and routes each key through `set_item`.
- `set_item` expands environment variables in values, parses type-specific representations, updates the corresponding `Config` field, and records origin metadata in `m_origins`.
- `set_value_in_file` validates a prospective value using a scratch `Config`, updates or appends the setting in text form, and writes the file atomically through `core::AtomicFile`.
- `find_directory_config` walks upward from the current directory until it hits a ceiling dir, ceiling marker, different device, filesystem root, non-owned directory, or a valid `ccache.conf`.

## Dependencies
- Internal: `core/atomicfile.hpp`, `core/common.hpp`, `core/exceptions.hpp`, `core/sloppiness.hpp`.
- Utilities: config reader, environment/path/filesystem helpers, parsing/formatting, directory entry metadata, umask scoping, tokenizer, Windows compatibility helpers.
- Platform APIs: `getpwuid`, `getuid`, `geteuid`, `access`, and direct `environ` scanning.

## Integration points
- `Context::initialize` calls `Config::read`, making this file the root of runtime policy for most of ccache.
- `ccache.cpp` consults many parsed settings here: compiler selection, storage mode, debug behavior, direct/depend mode, path hashing, response-file format, MSVC prefix parsing, and safety toggles.
- `storage::Storage` and logging initialization receive configuration derived from this module.
- Command-line tools that show, set, or edit configuration depend on `visit_items`, `get_string_value`, and `set_value_in_file`.

## Risks
- Configuration precedence is complex and cross-platform. Changes can easily shift behavior between system, cache-local, directory, env, and command-line layers.
- Directory-config safety rules are security-sensitive. Mistakes could let untrusted repos inject compiler commands, log-file paths, or storage endpoints.
- `parse_bool` deliberately treats environment booleans differently from file booleans; that nuance is user-visible and can surprise integrators if not tested.
- `file(GLOB)`-style issues do not apply here, but text-edit behavior in `set_value_in_file` depends on `ConfigReader` positional metadata staying consistent.

## Test/build signals
- The file contains explicit integrity checks like `check_key_tables_consistency` and several pure parser helpers that are ideal unit-test targets.
- Regression tests should cover precedence ordering, directory config discovery, safe/unsafe directory config enforcement, boolean negation semantics, and path-default selection on non-Windows vs Windows.
- Build-time coupling is high because `Config` is consumed by most subsystems; semantic breakage here will surface widely.
