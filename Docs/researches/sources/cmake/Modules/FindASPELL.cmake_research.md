# Research: sources/cmake/Modules/FindASPELL.cmake

## Purpose

`FindASPELL.cmake` locates the GNU Aspell library and/or executable, with component-aware behavior. It supports finding the linkable library interface, the `aspell` command-line tool, or both, then exposes component-specific result variables and imported targets.

## Important APIs/Data Structures

- Component model:
  recognized components are `ASPELL` and `Executable`; if no components are specified, both are implicitly requested and treated as required.
- Library-side discovery:
  `find_path(ASPELL_INCLUDE_DIR NAMES aspell.h)`,
  `find_path(ASPELL_PSPELL_INCLUDE_DIR NAMES pspell.h PATH_SUFFIXES pspell)`,
  and `find_library(ASPELL_LIBRARY NAMES aspell aspell-15 libaspell-15 libaspell)`.
- Executable-side discovery:
  `find_program(ASPELL_EXECUTABLE NAMES aspell)` and `execute_process(COMMAND ... --version)` for version extraction.
- Result handling:
  `find_package_handle_standard_args(ASPELL REQUIRED_VARS ... HANDLE_COMPONENTS VERSION_VAR ASPELL_VERSION REASON_FAILURE_MESSAGE ...)`.
- Exported variables:
  `ASPELL_FOUND`, `ASPELL_VERSION`, `ASPELL_INCLUDE_DIRS`, `ASPELL_LIBRARIES`, `ASPELL_ASPELL_FOUND`, and `ASPELL_Executable_FOUND`.
- Imported targets created only when `CMAKE_ROLE` is `PROJECT`:
  `ASPELL::ASPELL` and `ASPELL::Executable`.

## Control Flow

- The module initializes internal reason and required-variable accumulators.
- If the caller did not specify components, it sets `ASPELL` and `Executable` as the default component set and marks both as required.
- For the `ASPELL` component, it searches the header, optional backward-compatible `pspell.h`, and the library.
- It also supports backward compatibility with pre-4.1 projects by copying `ASPELL_LIBRARIES` into `ASPELL_LIBRARY` if only the old variable is defined.
- Library component success is computed from both include and library presence and stored in `ASPELL_ASPELL_FOUND`.
- For the `Executable` component, it searches `aspell`, marks component success/failure, and extracts a numeric version from `aspell --version` output when available.
- `find_package_handle_standard_args()` combines requested-component state and required variables into the final `ASPELL_FOUND`.
- If the package is not found, the module returns early.
- Otherwise it assembles `ASPELL_INCLUDE_DIRS` and `ASPELL_LIBRARIES`, adds the optional Pspell include directory, and creates imported targets whose implementation differs depending on whether the located library is an absolute path or a linker-name token.

## Dependencies

- Built-in CMake commands:
  `find_path`, `find_library`, `find_program`, `execute_process`, `cmake_parse_arguments` indirectly through the standard helper, `add_library`, `add_executable`, and property setters.
- Support module:
  `FindPackageHandleStandardArgs`.
- Runtime dependency for version detection:
  an invokable `aspell --version`.

## Integration Points

- Downstream code can request only the library, only the executable, or both by using `find_package(ASPELL COMPONENTS ...)`.
- Projects that execute spell checks at configure/build time can use `ASPELL_EXECUTABLE` or `ASPELL::Executable`.
- Projects compiling against Aspell can consume `ASPELL::ASPELL` or the raw include/library variables.
- The optional `pspell.h` discovery broadens integration for projects that still rely on the Pspell-compatible interface delivered by some Aspell installations.

## Risks

- Version detection depends on the executable component, so library-only discovery may leave `ASPELL_VERSION` unset even when the library is present.
- Component defaults are stricter than a naive caller may expect: omitting `COMPONENTS` requests both parts, which can fail on systems that intentionally ship only the library or only the tool.
- The library target can be `UNKNOWN IMPORTED` or `INTERFACE IMPORTED` depending on whether the library result is absolute, so downstream assumptions about target type should stay minimal.
- Reason strings are accumulated manually; missing multiple components can produce combined diagnostics that are accurate but somewhat coarse.

## Test/Build Signals

- Positive signal:
  `ASPELL_FOUND` true and requested component flags such as `ASPELL_ASPELL_FOUND` / `ASPELL_Executable_FOUND` set accordingly.
- Negative signal:
  component-aware failure from `find_package_handle_standard_args()`, with a composed reason message indicating missing header, library, or executable.
- Version signal:
  a successful `aspell --version` parse produces `ASPELL_VERSION`, confirming the executable path is usable, not merely present.
