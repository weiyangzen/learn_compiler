# Research: sources/distcc/test/comfychair.py

## Purpose
Provides a lightweight Python test framework used by the distcc test suite. It supplies per-test temporary directories, environment isolation, command execution helpers, cleanup ordering, skip semantics, and a CLI runner.

## Important APIs/Data Structures
- `class TestCase` is the core fixture abstraction with `setup()`, `runtest()`, and `teardown()` hooks.
- Cleanup machinery is managed through `_cleanups`, `add_cleanup()`, and `apply_cleanups()`.
- Command helpers include `runcmd_background()`, `run_captured()`, `runcmd_unchecked()`, and `runcmd()`.
- Assertion helpers cover equality, regex matching, and filesystem checks.
- `NotRunError` represents a skipped test rather than a failure.
- Suite runners: `runtest()`, `runtests()`, and `main()`.

## Control Flow
- `TestCase.__init__()` creates a per-test run directory under `_testtmp/<ClassName>`, snapshots the environment, and forces `LANG`/`LC_ALL` to `C`.
- `runtest()` instantiates the case, runs `setup()` then `runtest()`, reports failures, and always applies queued cleanups in reverse order.
- `main()` parses generic flags (`--list`, `--verbose`, `--post-mortem`) and either runs the requested tests by name or the default suite.

## Dependencies
- Standard-library only: `sys`, `os`, `re`, `shutil`, `getopt`, `traceback`, and optional `pdb`.
- Heavily relies on Unix process primitives such as `fork`, `execvp`, `waitpid`, and file descriptor redirection.

## Integration Points
- `testdistcc.py` subclasses `TestCase` extensively and uses `comfychair.main()` as its suite entry point.
- `onetest.py` invokes `comfychair.main()` with a single selected test case.

## Risks
- The framework is Unix-centric because it depends on `fork()` and direct PID management.
- `run_captured()` writes temporary `<pid>.out` and `<pid>.err` files in the working directory, so concurrent reuse outside the per-test directory model could collide.
- Error handling intentionally broad-catches exceptions for reporting, which can mask exception types during bulk execution.

## Test/Build Signals
- This file is itself the harness for the listed distcc tests rather than a subject under test.
- Its behavior is exercised transitively whenever `testdistcc.py` or `onetest.py` is run.
