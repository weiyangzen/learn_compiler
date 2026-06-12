# Research: sources/dtc/tests/test_kernel_dts

## Purpose
Implements an older ad hoc comparison harness that compiles a set of Linux DTS files with two different DTC binaries and compares the resulting DTBs. It is effectively a cross-version regression script, not part of the modern automated harness wiring in the listed build files.

## Important APIs/Data Structures
- The main data structure is the hard-coded `@boards` list of Linux board DTS names.
- Configuration variables `dtc_old`, `dtc_new`, `basic_options`, and `linux_dts_dir` define which compilers and source corpus are compared.
- Uses Perl built-ins and shell commands through `system()` and `unlink()` rather than project-local helper APIs.

## Control Flow
- Iterates over each board name, builds old/new DTB output paths in `/tmp`, runs both compilers, and then calls `cmp` when both outputs exist.
- Prints per-board command traces and failure notices but does not integrate with the standardized PASS/FAIL shell protocol.

## Dependencies
- Requires Perl, two externally supplied DTC binaries, a Linux DTS source tree at the configured path, and the `cmp` utility.
- The hard-coded absolute paths make it environment-specific out of the box.

## Integration Points
- Not referenced by `run_tests.sh`, `Makefile.tests`, or `meson.build` in the listed files, so it appears to be a standalone/manual regression helper.

## Risks
- Hard-coded absolute paths and kernel-tree location make the script brittle and likely stale in modern environments.
- Because it does not use the shared test harness conventions, its results are harder to aggregate automatically.

## Test/Build Signals
