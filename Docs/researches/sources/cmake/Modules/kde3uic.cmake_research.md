# Research: sources/cmake/Modules/kde3uic.cmake

## Purpose
Internal KDE3 helper script that runs the KDE UI compiler and post-processes the generated C++ source for localization/null-string compatibility.

## Important APIs/Data Structures
- Inputs: `KDE_UIC_EXECUTABLE`, `KDE_UIC_PLUGIN_DIR`, `KDE_UIC_H_FILE`, `KDE_UIC_FILE`, `KDE_UIC_CPP_FILE`.
- `execute_process` captures generated source into `_uic_CONTENTS`.
- `string(REGEX REPLACE ...)` rewrites `tr2i18n("", ...)` patterns to `QString::null`.
- `file(WRITE)` and `file(APPEND)` emit the final source.

## Control Flow
- Invokes the KDE UIC executable with plugin and translation options.
- Rewrites empty translation calls to `QString::null`.
- Writes required `kdialog.h` and `klocale.h` includes, then appends transformed generated code.

## Dependencies
- KDE3 toolchain and plugin directory.
- Used internally by `KDE3Macros.cmake`.

## Integration Points
- Produces generated `.cpp` output consumed by KDE3-based builds.

## Risks
- Hard-coded string rewrites assume specific UIC output patterns.
- Errors from `execute_process` are suppressed with `ERROR_QUIET`, which can hide failures until compile time.
- Tied to KDE3-era APIs.

## Test/Build Signals
- The generated `KDE_UIC_CPP_FILE` is the primary artifact.
- Build failures surface later if UIC output is missing or malformed.
