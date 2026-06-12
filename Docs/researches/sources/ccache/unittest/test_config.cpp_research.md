# Research: sources/ccache/unittest/test_config.cpp

## Purpose
This is the main specification suite for `Config`. It verifies defaults, file parsing, environment overrides, response-file format selection, in-place config editing, stringification, item visitation, and internal key-table consistency.

## Important APIs/data structures
- `Config` getters/setters for most user-visible ccache options.
- `Config::update_from_file`, `update_from_environment`, `set_value_in_file`, `get_string_value`, `visit_items`, and `check_key_tables_consistency`.
- `CompilerType`, `util::Args::ResponseFileFormat`, and `core::Sloppy` bit flags.
- `TestUtil::TestContext`, `util::setenv`, filesystem helpers, and `FMT` for fixture construction.

## Control flow
The suite starts by asserting default values across the config surface, including platform-specific defaults like `inode_cache`. It then loads a dense config file containing path expansion, booleans, sizes, sloppiness flags, and command prefixes; afterward it checks many error branches such as missing `=`, invalid booleans, bad sizes, relative base directories, and malformed environment substitutions. Later sections validate multiline continuation rules, environment-variable precedence (`CCACHE_COMPRESS` vs `CCACHE_NOCOMPRESS`), explicit and inferred response-file formats, config-file rewrites that preserve comments and multiline blocks, string conversion of option values, deterministic iteration order through `visit_items`, and the final structural sanity check for config key tables.

## Dependencies
The file depends on `ccache/config.hpp`, `ccache/core/exceptions.hpp`, `ccache/util/environment.hpp`, `ccache/util/file.hpp`, `ccache/util/filesystem.hpp`, `ccache/util/format.hpp`, doctest, and `testutil.hpp`.

## Integration points
`Config` is a cross-cutting integration point for compiler invocation, filesystem layout, storage selection, diagnostics, and direct/depend mode behavior. This suite also overlaps with `util::ConfigReader` and environment expansion logic, since config parsing delegates to those lower-level utilities.

## Risks
This suite is broad but brittle: any option rename, default-value change, formatting change in error messages, or change in visitation order will fail tests. It also encodes platform-specific assumptions like root-path syntax and Windows inode-cache defaults. Because it is highly declarative, accidental drift between docs, parser behavior, and serializer behavior is likely to surface here first.

## Test/build signals
`Config` is one of the strongest unit-level regression signals in the ccache test set. Passing it suggests the configuration contract, parser edge cases, and serializer/update helpers remain compatible with existing user config files.
