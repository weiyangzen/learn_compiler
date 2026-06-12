# Research: sources/cmake/Modules/FindSelfPackers.cmake

## Purpose
`FindSelfPackers.cmake` is a narrow utility finder for self-packing tools, currently only `upx`. It discovers one executable path for compressing executables and one for compressing shared libraries, then assigns default command-line flags.

## Important APIs/data structures
- `SELF_PACKER_FOR_EXECUTABLE` and `SELF_PACKER_FOR_SHARED_LIB` are the primary tool paths.
- Matching flag variables `SELF_PACKER_FOR_EXECUTABLE_FLAGS` and `SELF_PACKER_FOR_SHARED_LIB_FLAGS` default to `-q` when the tool path matches `upx`.
- `SelfPackers_FOUND` is set manually rather than through `find_package_handle_standard_args`.

## Control flow
The module includes `FindCygwin.cmake` and `FindMsys.cmake` to derive extra search roots, then runs `find_program` twice to locate `upx` for executable and shared-library use cases. It marks the tool paths advanced, assigns default flags based on whether the located path contains `upx`, marks those flags advanced too, and finally sets `SelfPackers_FOUND` true only if both tool-path variables are non-empty.

## Dependencies
- Includes `FindCygwin.cmake` and `FindMsys.cmake`.
- Uses `find_program` and manual boolean logic for the final result.

## Integration points
- Intended for build systems that want to post-process binaries with UPX after build or install steps.
- Distinguishes executable and shared-library packers even though both currently resolve to the same tool name.

## Risks
- The module effectively hardcodes UPX support while presenting a more general “self packers” abstraction.
- It does not verify tool functionality or version, only presence.
- Because the found result is manual, its semantics differ slightly from most other find modules that use standard-args handling.

## Test/build signals
- The only detection signal is whether `find_program` resolves both tool variables.
- Default flag assignment based on path matching `upx` is a weak sanity signal that the intended tool was found.
- No compile, execution, or version checks are performed.
