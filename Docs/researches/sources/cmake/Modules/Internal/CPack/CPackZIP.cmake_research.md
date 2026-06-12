# Research: sources/cmake/Modules/Internal/CPack/CPackZIP.cmake

## Purpose
This internal helper chooses a ZIP creation command for CPack by locating a supported zip tool and recording the command template and quoting behavior.

## Important APIs/Data Structures
- Internal-only guard on `CMAKE_BINARY_DIR`.
- Search targets: WinZip `wzzip`, `7z`, then Cygwin `zip`.
- Outputs: `CPACK_ZIP_COMMAND`, `CPACK_ZIP_NEED_QUOTES`, `ZIP_EXECUTABLE`.

## Control Flow
The file first rejects direct inclusion from a normal CMake project. It then searches for WinZip, falling back to 7-Zip, and finally to Cygwin’s `zip` if neither Windows-native tool is available. For the first tool found, it sets the command template CPack should use and notes whether file list entries require additional quoting.

## Dependencies
- Depends on external zip tools and optionally the `FindCygwin` module.

## Integration Points
- Used by CPack’s ZIP generator to build the actual archive command line.

## Risks
- Tool discovery order changes the command semantics and quoting expectations.
- If no zip tool is found, the file does not itself raise a fatal error, so the later generator stage must detect the missing command.

## Test/Build Signals
- Success is visible when `CPACK_ZIP_COMMAND` and `ZIP_EXECUTABLE` are set.
- Missing output variables indicate no supported ZIP tool was found.
