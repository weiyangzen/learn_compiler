# Research: sources/distcc/find_c_extension.sh

## Purpose
`find_c_extension.sh` locates the unique build-output directory containing the compiled `distcc_pump_c_extensions` shared library.

## Important APIs/Data Structures
- Input argument `builddir`.
- Glob pattern `$builddir/_include_server/lib.*/include_server/distcc_pump_c_extensions*.[sd][ol]*` matches `.so` and `.dll` variants.
- Exit status distinguishes success from not-found or ambiguous multi-architecture cases.

## Control Flow
The script lists matching shared libraries under the include-server build tree. If none are found, it prints an error and exits 1. If more than one is found, it reports ambiguity and exits 1. Otherwise it prints the directory name containing the single shared object and exits 0.

## Dependencies
- POSIX shell, `ls`, `wc`, and `dirname`.
- The Python extension build layout created by `include_server/setup.py`.

## Integration Points
- `Makefile.in` uses this script to set `PYTHONPATH` correctly before running include-server tests.
- It bridges Python test execution to distutils/setuptools output directories without hard-coding the ABI-specific subpath.

## Risks
- Relies on `ls` plus shell globbing, which is brittle when no matches occur or filenames contain whitespace.
- Multi-architecture or repeated builds in one tree cause ambiguity by design and require manual cleanup.

## Test/Build Signals
This script is itself a build signal for successful extension compilation. `include-server-maintainer-check` fails early if it cannot locate exactly one shared library directory.
