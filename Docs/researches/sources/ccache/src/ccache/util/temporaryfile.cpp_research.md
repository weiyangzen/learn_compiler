# Research: sources/ccache/src/ccache/util/temporaryfile.cpp
## Purpose
`temporaryfile.cpp` creates uniquely named temp files in a target directory, with permissions and close-on-exec handling aligned with ccache’s broader file utilities.

## Important APIs/Data Structures
The central API is `TemporaryFile::create(path_prefix, suffix)`. The implementation uses `mkstemps` or `bsd_mkstemps`, wraps the result in `Fd`, calls `set_cloexec_flag`, and on non-Windows sets mode bits based on `get_umask()`.

## Control Flow
Creation first ensures the parent directory exists. It then builds a filename template of `<prefix>.tmp.XXXXXX<suffix>`, calls the platform temp-file creator, checks for failure, applies descriptor flags and permissions, and returns a `TemporaryFile`. `is_tmp_file` simply checks whether the filename contains the temp infix marker.

## Dependencies
It depends on `file.hpp`, `filesystem.hpp`, `format.hpp`, `path.hpp`, and `process.hpp`, plus `mktemp` compatibility on Windows and `<unistd.h>` where available.

## Integration Points
This module underpins atomic file replacement in `file.cpp` and any other subsystem that needs collision-resistant scratch files colocated with a final destination.

## Risks
The Windows branch explicitly works around problematic MinGW `mkstemp` behavior, which signals historical portability pain. Temp files are created on disk and left for callers to manage, so abandoned files are possible.

## Test/Build Signals
Platform branching around `mkstemps`, permission setting, and parent-directory creation should be covered. The public `is_tmp_file` heuristic is simple but behaviorally important for cleanup code.
