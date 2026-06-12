# Research: sources/cmake/Modules/Internal/CPack/CPack.RuntimeScript.in

## Purpose
This shell template is a macOS launcher wrapper used by CPack to start a packaged GUI/runtime binary, with legacy X11 bootstrap logic for older macOS releases.

## Important APIs/Data Structures
- Template variable: `@CPACK_EXECUTABLE_NAME@`.
- Shell state: `CWD`, `TMP`, `DISPLAY`, parsed `major/minor/build` from `sw_vers`.
- Uses temporary helper script `getdisplay.sh` and temporary file `$TMP/display`.

## Control Flow
The script computes its own directory, checks the macOS version via `sw_vers`, and for versions older than 10.5 tries to ensure X11 startup files exist, writes a helper script that records the display, launches X11 via `open-x11` or `open -a XDarwin`, waits for a display file, then exports `DISPLAY`. It strips a `-psn_` launcher argument when present and finally `exec`s the packaged binary from `bin/`. The file contains duplicated version-check and old-X11 bootstrap blocks, which suggests accumulated legacy maintenance.

## Dependencies
- macOS userland tools: `sw_vers`, `ps`, `grep`, `sed`, `open-x11`/`open`, `id`.
- CPack template substitution for the executable name.

## Integration Points
- Installed as a runtime entry script around packaged binaries, likely for app bundle or drag-and-drop style distributions.

## Risks
- The script writes to fixed paths like `/tmp/arguments.log` and `/tmp/slicer.output`, which is noisy and brittle.
- X11 handling is legacy-specific and duplicated; maintenance risk is high.
- Behavior is clearly macOS- and historical-environment-specific rather than portable.

## Test/Build Signals
- Success ends by `exec`ing `bin/@CPACK_EXECUTABLE_NAME@`.
- Runtime failures show up as missing X11/display setup or the wrapped executable failing after launch.
