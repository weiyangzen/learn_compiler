# Research: sources/ccache/test/msvc/test_basic_functionality.py

## Purpose
This pytest module checks a small set of end-to-end MSVC caching behaviors: basic cache hits, macro-definition misses, and `CCACHE_BASEDIR` path normalization.

## Important APIs/Data Structures
- `test_basic_compilation` compiles the same source multiple times with and without explicit `/Fo` output naming and checks miss/hit counters plus output object creation.
- `test_define_change_is_miss` verifies that changing `/DVALUE=` changes the cache key and produces a second miss.
- `test_basedir_normalizes_paths` enables `CCACHE_NOHASHDIR` and `CCACHE_BASEDIR`, compiles identical sources from two subdirectories, and expects the second compile to hit the cache.
- All tests use the `ccache_test` fixture from `conftest.py`.

## Control Flow
Each test writes source files into the fixture-managed work directory, invokes `ccache_test.compile` with `cl` arguments, reads aggregate stats after each step, and asserts the expected hit/miss progression. The basedir test also mutates the fixture environment before compilation to exercise path normalization semantics.

## Dependencies
This file depends on pytest, the fixture/helper APIs from `conftest.py`, native `cl.exe`, and a functioning `ccache.exe`.

## Integration Points
It is the consumer of the MSVC fixture layer and provides focused validation for the Windows/MSVC caching path, complementing the larger shell-based Unix-oriented test harness.

## Risks
The test surface is intentionally small, so it will not catch all MSVC-specific regressions. It also relies on aggregate counters, which means unrelated stat semantics changes could require test updates. Path-normalization behavior can be sensitive to environment and compiler invocation details.

## Test/Build Signals
These are direct test signals. Passing results show that ccache can wrap `cl`, produce hits on repeated compilations, distinguish macro changes, and honor `CCACHE_BASEDIR` for identical sources built from different working directories.
