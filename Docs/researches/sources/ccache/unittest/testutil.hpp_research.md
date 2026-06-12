# Research: sources/ccache/unittest/testutil.hpp

## Purpose
This header declares the shared unit-test fixture `TestUtil::TestContext` used to isolate filesystem state between tests.

## Important APIs/data structures
- Namespace `TestUtil`.
- Class `TestContext` with public constructor/destructor.
- Private members `m_test_dir` and static `m_subdir_counter`.
- `_MSC_VER` guard enabling `DOCTEST_CONFIG_USE_STD_HEADERS` for MSVC builds.

## Control flow
The header itself contains no runtime control flow, but it defines the object lifecycle contract implemented in `testutil.cpp`: construct before a test that writes local files, destroy when the test scope ends.

## Dependencies
It includes `<cstddef>` and `<filesystem>`. The MSVC-specific doctest macro is the only build-configuration logic in the header.

## Integration points
This header is included by most filesystem-oriented test files in the subset. It is the common entry point for per-test cwd isolation.

## Risks
Because the class is tiny and widely included, interface changes ripple through many tests. The MSVC doctest macro also means this header participates in test-build portability, not just fixture declaration.

## Test/build signals
There are no direct tests in the header, but build success across MSVC and consistent fixture instantiation across suites depend on it remaining stable.
