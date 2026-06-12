# Research: sources/cmake/Modules/FindRuby.cmake

## Purpose
`FindRuby.cmake` locates a Ruby interpreter and optionally Ruby development artifacts. It supports modern component-based usage, multiple virtual-environment styles, imported targets for both embedding and extension modules, and backward compatibility with older `RUBY_*` variable names.

## Important APIs/data structures
- Policy `CMP0185` controls whether deprecated uppercase compatibility variables remain active.
- `_Ruby_POSSIBLE_EXECUTABLE_NAMES` is built from supported and unsupported Ruby version suffixes.
- `Ruby_FIND_VIRTUALENV` selects among `FIRST`, `ONLY`, and `STANDARD` search strategies for RVM/RBENV handling.
- Helper functions `_RUBY_VALIDATE_INTERPRETER`, `_RUBY_CONFIG_VAR`, `_RUBY_CHECK_RVM`, `_RUBY_CHECK_RBENV`, `_RUBY_CHECK_BREW`, and `_RUBY_CHECK_SYSTEM` structure the search.
- Core outputs include `Ruby_EXECUTABLE`, `Ruby_VERSION*`, `Ruby_INCLUDE_DIRS`, `Ruby_LIBRARY`, `Ruby_LIBRARIES`, and imported targets `Ruby::Interpreter`, `Ruby::Ruby`, and `Ruby::Module`.

## Control flow
The module first mirrors old uppercase input variables into camel-case form when compatibility policy allows. It builds a candidate executable-name list, validates `Ruby_FIND_VIRTUALENV`, and searches in order across RVM, RBENV, Homebrew, and system installations depending on the chosen strategy. Once `Ruby_EXECUTABLE` is selected, it repeatedly queries `RbConfig::CONFIG` to populate version, architecture, header, extension-suffix, and library-path metadata, caching the results keyed by the last queried interpreter. It then finds headers and the shared library, computes component-specific required variables, sets `Ruby_Interpreter_FOUND` and `Ruby_Development_FOUND`, finalizes with `find_package_handle_standard_args`, and creates imported targets with platform-specific link behavior for extension modules.

## Dependencies
- Heavy use of `execute_process` against the Ruby interpreter and optionally `brew`.
- Uses `find_program`, `find_path`, `find_library`, `cmake_path`, and `FindPackageHandleStandardArgs`.
- Depends on Ruby’s `RbConfig` module and on environment variables such as `MY_RUBY_HOME` and `RBENV_ROOT`.

## Integration points
- Component-based `find_package(Ruby COMPONENTS Interpreter Development)` is the primary entry point.
- `Ruby::Ruby` models embedding against libruby, while `Ruby::Module` models native extension builds and injects visibility and unresolved-symbol behavior appropriate for plugin-style loading.
- Backward compatibility still exposes `RUBY_*` outputs for older callers.

## Risks
- The search order is sophisticated but stateful; a cached interpreter can mask environment changes until the cache is cleared.
- `Ruby::Module` intentionally behaves differently by platform, especially on macOS and ELF systems where unresolved symbols are expected to resolve at load time.
- The module supports old and unsupported Ruby versions in the search list, so discovery and official support are not the same thing.

## Test/build signals
- Interpreter validation is explicit: `ruby -e "puts RUBY_VERSION"` must run successfully and satisfy requested version constraints.
- The repeated `RbConfig` queries are strong build-readiness signals because they derive actual include and library paths from the chosen interpreter.
- `find_package_handle_standard_args` uses component-aware required-variable sets, so interpreter-only and development-capable configurations are distinguished clearly.
