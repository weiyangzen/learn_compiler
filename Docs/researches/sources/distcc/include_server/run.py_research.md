# Research: sources/distcc/include_server/run.py

## Purpose
This script is a launcher that finds the compiled C extension library directory, overwrites `PYTHONPATH` to point at it, and then `exec`s another command such as `include_server.py` or a test module.

## Important APIs/Data Structures
- `USAGE` and `usage()`
- `DEFAULT_PATH = "c_extensions/build/lib.*/*"`
- Top-level script flow rather than reusable functions

## Control Flow
On startup the script:
1. Validates argv length.
2. Resolves its own directory.
3. If `--run_in_install` is present, assumes an installed layout and sets `lib_directory` to `../../lib` relative to the script.
4. Otherwise glob-matches `c_extensions/build/lib.*/*` under the source tree and requires exactly one match.
5. Replaces `PYTHONPATH` with that library directory.
6. Calls `os.execv()` on the requested command path relative to the script directory.
7. If `execv()` fails, it prints an error to stderr.

## Dependencies
- Stdlib only: `os`, `sys`, `glob`

## Integration Points
- Intended wrapper for starting `include_server.py` or running tests with the locally built extension module available.
- The usage text documents both source-tree and installed-tree execution modes.

## Risks
- It completely overwrites `PYTHONPATH` rather than appending, which is intentional for performance but can hide other dependencies.
- The source-tree mode requires exactly one extension build output match; parallel builds or stale artifacts can make it abort.
- All logic runs at import time, so the file is strictly a script, not a library.

## Test/Build Signals
- No dedicated test file is listed.
- Practical signal is whether launcher invocations find exactly one extension build and successfully exec the target command.
- Failure messages distinguish missing extension builds from ambiguous multiple-build outputs.
