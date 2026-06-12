# Research: sources/coccinelle/bundles/pyml/pyml-current/pyml_tests_common.ml

## Purpose
`pyml_tests_common.ml` provides the shared test harness used by `pyml_tests.ml`. It owns test registration, result reporting, Python runtime initialization, environment diagnostics, and final process exit behavior.

## Important APIs/Data Structures
- `type status = Passed | Failed of string | Disabled of string`: uniform result contract for all tests.
- `tests : (string * (unit -> status)) Queue.t`: global FIFO storage for registered tests.
- `add_test ~title f`: registration API used by individual test files.
- Mutable state:
  `use_version` stores requested Python major/minor overrides,
  `failed` tracks whether any test failed.
- Execution helpers:
  `launch_test`, `launch_tests`, `enable_only_on_unix`, `show_environment_variable`, `main`.

## Control Flow
- Test modules call `add_test`, which appends `(title, function)` pairs into the queue.
- `main` parses optional command-line version input.
  It accepts either no argument, a short major version, a `major.minor` form, or a library name; then stores the parsed version selection in `use_version`.
- `main` prints environment diagnostics, initializes Python through `Py.initialize`, reports the loaded library file and platform/build metadata, then calls `launch_tests`.
- `launch_tests` pops queued tests recursively until the queue is empty.
- `launch_test` wraps each test in exception handling.
  It renders `Passed`, `Failed`, and `Disabled` distinctly, treats `Py.E` as a Python exception failure with formatted type/value output, and marks unexpected OCaml exceptions as failures.
- After all tests run, `main` exits with code `1` if any test set `failed := true`.

## Dependencies
- `Queue`, `Printf`, `Format`, `Printexc`, `Sys` from the OCaml standard library.
- `Py` and `Pywrappers` for initialization and environment/build introspection.

## Integration Points
- All bundled PyML tests depend on this harness contract.
- `use_version` is read by tests such as the reinitialization test to preserve the originally requested interpreter version.
- Output format is user-facing and likely intended for CI logs or manual diagnosis when Python loading fails.

## Risks
- The command-line parser is intentionally small and only accepts a narrow set of version string formats.
- Recursive `launch_tests` is fine for this queue size but is still structurally recursive.
- Python initialization is centralized here, so a change in `Py.initialize` semantics affects the entire test suite.

## Test/Build Signals
- This file defines the top-level process failure policy for the PyML tests.
- It emits useful environment and loaded-library signals before running tests, which helps diagnose dynamic loader problems in bundled builds.
