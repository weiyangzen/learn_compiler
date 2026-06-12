# Research: sources/gcc/gcc/selftest.cc

## Purpose
This file implements the core mechanics of GCC's selftest framework: pass/fail accounting, assertion helpers, temporary-file utilities, deterministic quote handling, fixture lookup, and a small set of framework selftests.

## Important APIs/data structures
- `num_passes`: global pass counter incremented by successful assertions.
- `pass`, `fail`, `fail_formatted`: central result-reporting functions; failures print location/function context and abort.
- `assert_streq`, `assert_str_contains`, `assert_str_startswith`: string-oriented assertion implementations used by macros from `selftest.h`.
- `named_temp_file` and `temp_source_file`: RAII wrappers for temporary test artifacts; they optionally evict entries from `diagnostics::file_cache`.
- `auto_fix_quotes`: temporarily overrides global localized quote strings with stable C-locale-style quotes.
- `read_file`, `locate_file`, `path_to_selftest_files`: fixture-loading utilities.
- `test_runner`: timestamps a run and prints the final summary in its destructor.
- `selftest_cc_tests()`: sanity suite for framework primitives.

## Control flow
- `pass` only increments the counter; `fail` and `fail_formatted` print diagnostics and call `abort()`.
- `assert_streq` handles null-pointer cases explicitly, prints a `diff -up` between temporary files on mismatch, then aborts.
- Temporary-file classes allocate filenames in constructors and unlink/free them in destructors.
- `read_file` performs buffered reads with dynamic reallocation and terminates the buffer with `'\0'`.
- `selftest_cc_tests` runs small framework validations for `xstrndup`, assertions, temp files, `read_file`, and `locate_file`.

## Dependencies
- Uses GCC runtime support from `system.h`, `coretypes.h`, and `intl.h`.
- Depends on `diagnostics/file-cache.h` for cache eviction on temporary-file cleanup.
- Uses GCC/libiberty helpers such as `make_temp_file`, `concat`, `xrealloc`, `xstrdup`, `get_run_time`, and `pex_one`.

## Integration points
- Provides the implementation behind the macros and declarations in `selftest.h`.
- Used transitively by every GCC selftest suite.
- Fixture-path logic depends on `selftest-run-tests.cc` setting `path_to_selftest_files`.

## Risks
- Failures abort the process immediately, so one bad test stops the full run.
- `assert_streq` shells out to `diff`; environments lacking that tool or behaving differently could affect mismatch reporting.
- Quote normalization mutates globals, so misuse outside strict RAII scope could leak locale state across tests.
- `read_file` assumes successful allocation growth and uses process-aborting failure paths rather than recoverable errors.

## Test/build signals
- Entire implementation is compiled only when `CHECKING_P` is true.
- `selftest_cc_tests()` is the first suite invoked by `run_tests()`.
- The final summary format comes from `test_runner`, making this file central to `-fself-test` output.
