# Research: sources/gcc/gcc/selftest.h

## Purpose
This header defines GCC's in-process selftest framework API. It provides assertion macros, failure location tracking, temporary-file helpers, line-table test scaffolding, fixture lookup, and declarations for the many subsystem-specific selftest suites invoked by the harness.

## Important APIs/data structures
- `location`: captures `file`, `line`, and `function` for reporting.
- `SELFTEST_LOCATION`: macro that materializes a `location` from the current call site.
- Core entry points: `run_tests`, `pass`, `fail`, `fail_formatted`.
- Assertion helpers/macros: `ASSERT_TRUE`, `ASSERT_FALSE`, `ASSERT_EQ`, `ASSERT_NEAR`, `ASSERT_KNOWN_EQ`, `ASSERT_NE`, `ASSERT_MAYBE_NE`, `ASSERT_GT`, `ASSERT_LT`, `ASSERT_STREQ`, `ASSERT_STR_CONTAINS`, `ASSERT_STR_STARTSWITH`, `ASSERT_PRED1`, and related `_AT` forms.
- Temporary-file helpers: `named_temp_file`, `temp_source_file`.
- Environment stabilizer: `auto_fix_quotes`.
- Line-table test support: `line_table_case`, `line_table_test`, `for_each_line_table_case`.
- Fixture helpers: `read_file`, `locate_file`, `path_to_selftest_files`.
- `test_runner`: scoped run-summary helper.
- Large block of `extern void ..._cc_tests();` declarations used as suite registration-by-convention.

## Control flow
- User-facing macros evaluate expressions, build a descriptive string, and route success/failure through `pass` or `fail`.
- `_AT` variants allow a caller to report failures against a specific effective location rather than the macro expansion site.
- RAII classes encapsulate setup/teardown for temporary files, quote overrides, and temporary line-table replacement.
- `run_tests()` is declared here but implemented separately to keep linkage layering under control.

## Dependencies
- Gated entirely by `#if CHECKING_P` so production builds erase the framework.
- References GCC-specific facilities such as `ATTRIBUTE_NORETURN`, `ATTRIBUTE_PRINTF_2`, `known_eq`, `maybe_ne`, and global line-table state.
- Forward declares `diagnostics::file_cache` to avoid heavy includes in the interface.

## Integration points
- Included by selftest implementations across GCC subsystems.
- The suite declarations are the handshake between individual test translation units and the master harness in `selftest-run-tests.cc`.
- `named_temp_file` cache-eviction support ties tests into diagnostic source-file caching behavior.

## Risks
- Macro-based assertions can evaluate arguments exactly once in most cases, but side effects still make tests harder to read and audit.
- Because the declarations vanish outside checking builds, accidental use from normal code will create configuration-specific breakage.
- The long manual list of `..._cc_tests` declarations must stay synchronized with the actual test implementation set.

## Test/build signals
- Explicitly documented as code that should disappear in production configurations.
- Serves as the public contract for `-fself-test`.
- Presence of numerous subsystem suite declarations is a strong indicator that GCC uses static linkage rather than dynamic test registration.
