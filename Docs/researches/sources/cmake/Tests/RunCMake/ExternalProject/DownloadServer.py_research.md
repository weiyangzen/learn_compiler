# Research: sources/cmake/Tests/RunCMake/ExternalProject/DownloadServer.py

## Purpose
Implements a tiny local HTTP server helper used to exercise timeout, inactivity, and resume behavior without contacting remote infrastructure. RunCMake suite for ExternalProject argument validation, step orchestration, downloads, environment handling, and CMP0114 semantics. Representative cases: BadIndependentStep1, BadIndependentStep2, NoOptions, SourceEmpty, SourceMissing, SourceDirExisting.

## Important APIs/Data Structures
- Classes: `SimpleHTTPRequestHandler`.
- CLI surface: `--speed_limit`, `--limit_duration`, `--file`, `--subprocess`.

## Control Flow
The script parses CLI arguments, optionally respawns itself in `--subprocess` mode, launches a background HTTP server thread, coordinates startup with a threading barrier, and serves one deliberately controlled response whose speed can be throttled to trigger ExternalProject download edge cases.

## Dependencies
- Standard-library dependencies include `http.server`, `argparse`, `threading`, `subprocess`, `time`, `sys`, and `os`.
- Called from ExternalProject RunCMake cases that need a deterministic local download endpoint.

## Integration Points
- Writes the chosen URL into a file so sibling CMake tests can read it and pass it back into `ExternalProject` download logic.
- Its single-request lifecycle and barrier synchronization are tuned for the harness pattern in `ExternalProject/RunCMakeTest.cmake`.

## Risks
- Thread/barrier timing makes the helper sensitive to host scheduling and timeout budgets.
- Because stdout/stderr are suppressed in the spawned subprocess, debugging failures can require inspecting the harness logs rather than this helper directly.

## Test/Build Signals
- The CLI flags (`--speed_limit`, `--limit_duration`, `--file`) map directly to RunCMake timeout and inactivity scenarios.
- Single-request server behavior shows the file is meant for bounded, deterministic regression execution rather than general-purpose serving.
