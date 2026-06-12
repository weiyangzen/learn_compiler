# Research: sources/gcc/libffi/testsuite/emscripten/conftest.py

## Purpose
Pytest fixture layer for browser-based Emscripten tests. It standardizes how Selenium runners host the generated Wasm assets and initialize the modularized Emscripten module.

## Important APIs/Data Structures
- `BaseRunner`, derived from `pytest_pyodide.runner._BrowserBaseRunner`.
- Browser-specific subclasses `FirefoxRunner` and `ChromeRunner`.
- Fixtures: `selenium_class_scope`, `selenium`, `web_server_main`.
- `RUNNER_DICT` maps browser names to runner classes.

## Control Flow
- `web_server_main` starts a temporary web server rooted at the testsuite path.
- `selenium_class_scope` instantiates a browser runner for each supported browser, binds it to the test class's `TEST_BUILD_DIR`, and tears down the driver at the end.
- `BaseRunner.prepare_driver()` computes a `base_url` and loads `test.html`.
- `javascript_setup()` initializes the Emscripten modularized factory via `await globalThis.Module()`.
- The function-scoped `selenium` fixture refreshes the page every 50 calls to avoid Firefox memory issues and clears browser logs before each test.

## Dependencies
- `pytest`, `pytest_pyodide`, and Selenium-capable browser drivers.
- `spawn_web_server` for serving generated `test.js`/`test.html`.
- Test classes must define `TEST_BUILD_DIR`.

## Integration Points
- Consumed by `test_libffi.py`.
- Matches the output format of `build-tests.sh`, which writes per-suite directories containing `test.html` and `test.js`.
- Uses Emscripten's modularized JS API rather than Pyodide loading.

## Risks
- Browser coverage is limited to Chrome and Firefox; Node support is explicitly still TODO.
- The code depends on private-ish `runner._BrowserBaseRunner`, which can drift across `pytest_pyodide` versions.
- The page refresh heuristic hides, rather than fixes, long-session browser memory growth.

## Test/Build Signals
- Fixture setup prints Selenium logs during teardown, which helps diagnose JS-side failures.
- Reaching `javascript_setup()` successfully implies that the generated `Module` factory is present and callable.
- The explicit refresh threshold is a signal that the suite is expected to execute many function invocations per browser session.
