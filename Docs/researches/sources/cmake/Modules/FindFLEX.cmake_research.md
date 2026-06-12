# Research: sources/cmake/Modules/FindFLEX.cmake

## Purpose
`FindFLEX.cmake` locates the Flex scanner generator and optional runtime library, reports its version, and provides macros to generate scanners and wire them to Bison outputs.

## Important APIs/data structures
- Result variables: `FLEX_FOUND`, `FLEX_VERSION`, `FLEX_INCLUDE_DIRS`, `FLEX_LIBRARIES`.
- Cache variables: `FLEX_EXECUTABLE`, `FL_LIBRARY`, `FLEX_INCLUDE_DIR`.
- Public macros: `FLEX_TARGET`, `ADD_FLEX_BISON_DEPENDENCY`.
- Per-target outputs: `FLEX_<name>_DEFINED`, `FLEX_<name>_INPUT`, `FLEX_<name>_OUTPUTS`, `FLEX_<name>_OUTPUT_HEADER`, `FLEX_<name>_OPTIONS`.

## Control flow
The module finds `flex`, `libfl`, and `FlexLexer.h`, then runs `flex --version` to extract `FLEX_VERSION`. If `flex` exists, it defines `FLEX_TARGET`, which parses arguments, determines working-directory behavior based on policy `CMP0098`, resolves absolute output paths, merges deprecated `COMPILE_FLAGS` with modern `OPTIONS`, optionally adds `--header-file=...`, creates required output directories, and emits an `add_custom_command()` that runs Flex. It also defines `ADD_FLEX_BISON_DEPENDENCY`, which attaches the Bison-generated header to Flex outputs through `OBJECT_DEPENDS`. Finally it validates discovery with `find_package_handle_standard_args()`.

## Dependencies
- `FindPackageHandleStandardArgs`
- External `flex` executable
- Integration expectation with `FindBISON` for parser/scanner coupling

## Integration points
- Projects use `flex_target()` to generate source files and then compile `FLEX_<name>_OUTPUTS`.
- `add_flex_bison_dependency()` bridges this module to `FindBISON` by keying off shared per-target variable conventions.

## Risks
- The scanner-generation macros are only defined when `FLEX_EXECUTABLE` is found; callers that assume they always exist can fail unexpectedly.
- Deprecated `COMPILE_FLAGS` and modern `OPTIONS` both feed the same internal list, which can preserve legacy quirks.
- `FLEX_LIBRARIES`/`FLEX_INCLUDE_DIRS` may be empty even when scanner generation works, because the runtime library is optional in many use cases.

## Test/build signals
- Successful configuration requires only `FLEX_EXECUTABLE`; version parsing is an extra runtime validation step.
- `FLEX_<name>_OUTPUTS` being generated and compiled is the core build signal.
- Dependency propagation from `ADD_FLEX_BISON_DEPENDENCY` is visible when scanner rebuilds track parser-header changes.
