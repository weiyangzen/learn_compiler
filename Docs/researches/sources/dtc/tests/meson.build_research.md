# Research: sources/dtc/tests/meson.build

## Purpose
Defines the Meson/Ninja-side equivalent of the DTC tests build graph. It declares helper libraries, generated DTB fixtures, per-test executables, environment setup for Python/YAML, and serialized invocations of `run_tests.sh` grouped by test type.

## Important APIs/Data Structures
- `trees`, `dumptrees`, and `dumptrees_dtb` are the core fixture-producing build objects.
- The `tests` array is the main registration structure for C executables, with conditional extension when `dl` support is found.
- `test_deps`, `env`, `run_test_types`, and `run_test_deps` model link dependencies, runtime environment, suite partitioning, and build ordering.

## Control Flow
- Builds `trees` and `dumptrees` first, then uses a `custom_target()` to materialize DTB fixtures in the build directory.
- Creates one executable per test name in the `tests` array, all sharing `testutils.c`, `util`, and `libfdt` dependencies.
- Detects optional Python and YAML availability to populate `env`, then instantiates one serialized Meson `test()` per test-type bucket, each delegating execution to `run_tests.sh -t <type>`.

## Dependencies
- Depends on Meson objects and variables defined outside this file such as `libfdt_inc`, `libfdt_dep`, `util_dep`, `dtc_tools`, `py`, `yaml`, and `pylibfdt_enabled`.
- Consumes the same listed C sources and shell harness files as the make build, but expresses them in Meson terms.

## Integration Points
- Mirrors the registration role of `Makefile.tests`, so cross-build parity depends on keeping the two lists aligned.
- Uses `run_tests.sh` as the runtime harness and exports `PYTHON`, `PYTHONPATH`, `NO_PYTHON`, and `NO_YAML` into that harness.

## Risks
- Conditional inclusion of `asm_tree_dump`/`value-labels` based on `dl` availability makes platform capability part of coverage.
- Since tests are launched by category through `run_tests.sh`, a mismatch between Meson buckets and shell-harness expectations can silently omit scenarios.

## Test/Build Signals
- Build and test coverage comes from this file wiring binaries, fixtures, and harness invocations together rather than from its own executable output.
