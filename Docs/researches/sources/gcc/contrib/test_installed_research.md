# Research: sources/gcc/contrib/test_installed

## Purpose
Generates a DejaGnu `site.exp` and runs GCC-family testsuites against already-installed `gcc`, `g++`, `gfortran`, and Objective-C front ends instead of a build tree.

## Important APIs/Data Structures
The main artifact is the generated `site.exp`, populated with paths such as `GCC_UNDER_TEST`, `GXX_UNDER_TEST`, `GFORTRAN_UNDER_TEST`, target triplet information, plugin settings, and optional compat-test configuration. Command-line options select compilers, testsuite location, temp directory, and plugin/build flags.

## Control Flow
The script refuses to run if a `site.exp` already exists, parses its own options until `--` or an unknown argument, infers `top_srcdir` from the script location, writes `site.exp`, and then invokes `runtest --tool ...` separately for each enabled frontend.

## Dependencies
Requires a shell environment with `runtest`, GCC testsuite sources, and optionally `config.sub`. It also assumes installed compiler binaries are reachable via explicit paths, `--prefix`, or `PATH`.

## Integration Points
This supports validation of installed toolchains outside normal build-tree testing. It reuses GCC's DejaGnu infrastructure while swapping in externally installed compiler executables.

## Risks
The generated `site.exp` is stateful and the script insists on an empty directory to avoid clobbering or mixing runs. Coverage is limited to the selected installed tools and whatever runtime environment DejaGnu discovers on the host.

## Test/Build Signals
The DejaGnu run itself is the signal. Successful creation of `site.exp` plus per-tool `runtest` execution indicates the harness is configured correctly.
