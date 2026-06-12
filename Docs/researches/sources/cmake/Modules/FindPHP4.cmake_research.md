# Research: sources/cmake/Modules/FindPHP4.cmake

## Purpose
`FindPHP4.cmake` is a legacy finder for obsolete PHP 4 development headers and the PHP interpreter executable. It exists to support very old extension/module build scenarios.

## Important APIs/data structures
- Public entrypoint: `find_package(PHP4)`.
- Result variable: `PHP4_FOUND`.
- Cache variables: `PHP4_INCLUDE_PATH`, `PHP4_EXECUTABLE`.
- Internal lists:
  - `PHP4_POSSIBLE_INCLUDE_PATHS`
  - `PHP4_POSSIBLE_LIB_PATHS` (declared but effectively unused by later logic)
  - `PHP4_FOUND_INCLUDE_PATH`.

## Control flow
The module hardcodes a small list of include roots and probes for `main/php.h` with `find_path()`. If found, it synthesizes `PHP4_INCLUDE_PATH` as a list containing the root include path plus `Zend`, `main`, and `TSRM` subdirectories. It independently resolves the interpreter with `find_program(PHP4_EXECUTABLE NAMES php4 php)`.

On Apple platforms it appends `-Wl,-flat_namespace` and a large list of `-U,<symbol>` entries to `CMAKE_SHARED_MODULE_CREATE_C_FLAGS`, clearly targeting legacy PHP extension linking requirements. Final success is delegated to `find_package_handle_standard_args()` using the executable and include path.

## Dependencies
- `FindPackageHandleStandardArgs.cmake`.
- No helper modules; search strategy is fully hardcoded.

## Integration points
- Intended consumers are old PHP extension builds that need both interpreter and header tree layout.
- The Apple-specific linker flag mutation affects global shared-module creation flags, so inclusion of this module has side effects beyond the package variables.

## Risks
- The module targets unsupported PHP 4 and uses static path guesses rather than modern discovery.
- Apple-specific mutations of `CMAKE_SHARED_MODULE_CREATE_C_FLAGS` are global and invasive.
- The interpreter search falls back to plain `php`, which may resolve a newer PHP and not actually match the header tree.

## Test/build signals
- Presence of `main/php.h` is the main development-header signal.
- `PHP4_INCLUDE_PATH` being constructed with Zend/main/TSRM subdirs indicates expected source layout compatibility.
- `PHP4_EXECUTABLE` is the runtime/interpreter signal.
- `find_package_handle_standard_args()` combines both into the final result.
