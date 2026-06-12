# Research: sources/cmake/Modules/Internal/CPack/CPackWIX.cmake

## Purpose
This internal helper locates the required WiX tool executables and normalizes the default install scope depending on whether WiX v4 or an older WiX toolset is being used.

## Important APIs/Data Structures
- Inputs: `CPACK_WIX_ROOT`, environment `WIX`, `CPACK_WIX_VERSION`, optional `CPACK_WIX_INSTALL_SCOPE`.
- WiX v4 output: `CPACK_WIX_EXECUTABLE`.
- Older WiX outputs: `CPACK_WIX_CANDLE_EXECUTABLE`, `CPACK_WIX_LIGHT_EXECUTABLE`.

## Control Flow
If `CPACK_WIX_ROOT` is unset, the file derives it from the `WIX` environment variable and normalizes slashes. For WiX v4 or newer it searches for the unified `wix` executable and defaults the install scope to `perMachine`. For older WiX versions it separately locates `candle` and `light` and defaults the install scope to `NONE`. Missing executables are fatal.

## Dependencies
- Requires a WiX installation and correct version metadata from the surrounding CPack flow.

## Integration Points
- Used by CPack’s WiX generator before actual MSI authoring and packaging.

## Risks
- Version-dependent executable selection means incorrect `CPACK_WIX_VERSION` can select the wrong tool contract.
- Environment-variable-based root discovery is fragile when multiple WiX versions are installed.

## Test/Build Signals
- Success leaves the appropriate WiX executable variables defined.
- Failure is explicit through `Could not find ... executable` messages.
