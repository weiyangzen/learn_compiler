# Research: sources/gcc/libffi/testsuite/emscripten/test_libffi.py

## Purpose
Browser-side pytest entry point for invoking Emscripten-built libffi tests one compiled object at a time. It converts compiled object filenames into JS-callable test entry points.

## Important APIs/Data Structures
- `libffi_tests(self, selenium, libffi_test)` is the shared test body.
- Test classes `TestCall` and `TestClosures` set `TEST_BUILD_DIR`.
- `pytest_generate_tests` parameterizes `libffi_test` from `*.o` filenames.
- `xfails` is the per-test known-failure registry.

## Control Flow
- For each browser fixture/class combination, pytest enumerates object-file stems in the relevant build directory.
- `libffi_tests` optionally marks expected failures, creates a fresh `Module()` in JS, then calls `TestModule._test__<object_stem>()`.
- JS exception handling treats Emscripten `ExitStatus(0)` as success and escalates nonzero statuses or non-exit exceptions.
- If the file is run as a script, it shells out to `build-tests.sh libffi.call`.

## Dependencies
- The Selenium/browser fixtures from `conftest.py`.
- A built test directory containing `.o` files and a modularized `Module` factory.
- `pytest` and Python `pathlib`/`subprocess`.

## Integration Points
- Expects `build-tests.sh` to have renamed each source file's `main` to `test__<stem>`.
- Covers both `libffi.call` and `libffi.closures` by reusing the same fixture logic with different directories.
- The `xfails` table is the natural place to record architecture- or browser-specific regressions.

## Risks
- Object-stem discovery assumes a one-to-one mapping between `.o` files and exported `test__` entry points.
- Re-initializing `Module()` per test isolates state but increases runtime overhead.
- The `__main__` helper only builds `libffi.call`, so it is incomplete as a general suite driver.

## Test/Build Signals
- Successful invocation requires the JS runtime to expose `_test__<name>` symbols.
- Nonzero C `exit()` values become JS-side hard failures with the status code preserved.
- Empty `xfails` means the suite currently expects full pass coverage unless configured otherwise.
