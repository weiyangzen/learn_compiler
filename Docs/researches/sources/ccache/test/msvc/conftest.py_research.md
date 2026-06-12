# Research: sources/ccache/test/msvc/conftest.py

## Purpose
This file defines pytest fixtures and a helper context for MSVC-specific integration tests that exercise `ccache.exe` together with `cl.exe`.

## Important APIs/Data Structures
- `CcacheTest` is the central helper class. It owns temporary cache, work, and log directories plus an environment configured with `CCACHE_DIR` and `CCACHE_LOGFILE`.
- `__enter__` and `__exit__` create and clean temporary resources, and dump the ccache log on failure.
- `_run`, `run`, and `compile` wrap `subprocess.run`, with `compile` specifically invoking `[ccache_exe, "cl", ...]`.
- `stats()` runs `ccache --print-stats --format json` and returns summarized hit/miss counts.
- Pytest hooks/fixtures add a required `--ccache` option, verify that `cl.exe` exists in `PATH`, and yield a configured `CcacheTest`.

## Control Flow
Each test gets a fresh `CcacheTest` context. Entering the context creates isolated cache/work/log directories, clones the environment, sets ccache env vars, and zeroes stats. Test methods then invoke ccache-wrapped compiler commands and inspect JSON stats. On fixture teardown, the helper prints the log if the test failed and removes all temporary directories.

## Dependencies
This file depends on Python standard-library modules plus `pytest`. It assumes `ccache.exe` is provided explicitly through `--ccache` and that `cl.exe` is discoverable on the host.

## Integration Points
`test_basic_functionality.py` uses the `ccache_test` fixture defined here. The helper mirrors the shell-based integration harness concept but is tailored for native pytest/MSVC workflows.

## Risks
These tests depend on an external MSVC environment, so failures can reflect host setup rather than ccache regressions. Cleanup is best-effort with `ignore_errors=True`, so leaked temp directories are possible on unusual failures. The stats parser assumes specific JSON counter names from the ccache CLI.

## Test/Build Signals
The file is itself part of the MSVC test signal path: successful fixture setup proves both `ccache.exe` and `cl.exe` are available, and log dumping on failure improves debuggability for Windows-specific cache regressions.
