# Research: sources/cmake/Modules/FindRTI.cmake

## Purpose
`FindRTI.cmake` locates HLA RTI implementations, with explicit bias toward CERTI and MAK RTI packaging conventions. It gathers the main RTI library, optional `FedTime`, include headers, and a default compile definition used by downstream code.

## Important APIs/data structures
- `RTI_DEFINITIONS` is initialized to `-DRTI_USES_STD_FSTREAM`.
- `RTI_POSSIBLE_DIRS` contains ordered candidate roots, including environment and Windows registry locations.
- `RTI_LIBRARY`, `RTI_FEDTIME_LIBRARY`, `RTI_INCLUDE_DIR`, and aggregate `RTI_LIBRARIES` are the key outputs.
- `RTI_MESSAGE_QUIETLY` is a small macro to emit status messages only when the package is not quiet.

## Control flow
The module seeds candidate install roots, temporarily overrides `CMAKE_FIND_LIBRARY_PREFIXES` to allow MAK’s `lib` prefix on Windows, and searches for the main RTI library, optional `FedTime`, and `RTI.hh` include directory. It appends found libraries into `RTI_LIBRARIES`, restores the original library-prefix setting, and uses `find_package_handle_standard_args` to determine `RTI_FOUND`.

## Dependencies
- Uses `find_library`, `find_path`, and Windows registry path syntax.
- Depends on `FindPackageHandleStandardArgs`.
- No imported targets are defined; downstream usage is variable-based.

## Integration points
- Consumers link with `RTI_LIBRARIES`, include `RTI_INCLUDE_DIR`, and may propagate `RTI_DEFINITIONS`.
- The module documentation suggests wrapping the outputs into a user-created `RTI::RTI` interface target.
- `CERTI_HOME` is the main non-Windows environment integration point.

## Risks
- Detection is vendor-specific and depends on a short list of known install roots, so other RTI implementations may be missed.
- The module treats `FedTime` as optional but appends it opportunistically, which can make link behavior vary between installations.
- It does not validate API compatibility across RTI distributions beyond locating names that look correct.

## Test/build signals
- Status messages for each found or missing artifact provide lightweight configuration diagnostics.
- A successful package requires the main RTI library and include directory; `FedTime` is only an auxiliary signal.
- No compile or symbol tests are performed.
