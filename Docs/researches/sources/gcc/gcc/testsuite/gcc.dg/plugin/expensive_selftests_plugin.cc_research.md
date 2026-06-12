# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/expensive_selftests_plugin.cc

## Purpose
- Runs expensive diagnostic selftests at plugin-finish time, mainly to stress fix-it handling on very long source lines.
- It is loaded as a plugin so the selftests run inside a fully initialized GCC process.

## Important APIs/Data Structures
- Important APIs are `for_each_line_table_case`, `line_table_test`, `rich_location`, `diagnostic_show_locus`, `diagnostics::changes::change_set`, and the selftest `test_runner`.
- Key helpers are `verify_column`, `test_richloc`, and `test_fixit_on_very_long_line`.

## Control Flow
- When `CHECKING_P` is true, `plugin_init` registers `expensive_tests` on `PLUGIN_FINISH`.
- The callback synthesizes temporary files with long lines, creates insert/replace/remove fix-its across many column combinations, and ensures both the printer and diff generator survive.

## Dependencies
- Depends on GCC selftest infrastructure, line-map test helpers, diagnostic change-set support, and temporary-file creation.
- In non-checking builds it depends only on being able to emit a note that self-tests are disabled.

## Integration Points
- Direct producer for the summary line matched by `expensive-selftests-1.c`.
- The harness contributes no semantics beyond giving the plugin a translation unit to finish.

## Risks
- The test explores extreme line widths and column encodings, which are classic off-by-one and representation-limit failure zones.
- It is primarily a robustness test, not a golden-output test.

## Test/Build Signals
- Contains conditional behavior under `#if CHECKING_P`.
- Success is reported either by the selftest runner summary or by `self-tests are not enabled in this build`.
