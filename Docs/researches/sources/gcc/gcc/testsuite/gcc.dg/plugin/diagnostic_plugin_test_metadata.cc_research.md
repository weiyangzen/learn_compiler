# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/diagnostic_plugin_test_metadata.cc

## Purpose
- Exercises `diagnostics::metadata` by attaching CWE and rule metadata to a synthetic warning about `gets`.
- The goal is formatter coverage rather than deep semantic analysis.

## Important APIs/Data Structures
- Important APIs are `gcc_rich_location`, `diagnostics::metadata`, `diagnostics::metadata::precanned_rule`, and `warning_meta`.
- `check_for_named_call` filters GIMPLE calls to `gets` and `m.add_cwe(242)` / `m.add_rule(...)` build the metadata payload.

## Control Flow
- `plugin_init` registers a GIMPLE pass after `ssa`.
- During execution the pass recognizes `gets`, constructs a rich location, attaches metadata, and emits `warning_meta` with text `never use %qs`.

## Dependencies
- Depends on GIMPLE scanning, `gcc-rich-location.h`, and diagnostic metadata support.
- The HTML and SARIF tests additionally rely on backend-specific metadata serialization driven by this file.

## Integration Points
- Direct producer for `diagnostic-test-metadata.c`, `diagnostic-test-metadata-html.c`, and `diagnostic-test-metadata-sarif.c` plus their validators.
- The constants `242` and `STR34-C` are part of the downstream test contract.

## Risks
- Only one trigger (`gets`) and one metadata bundle are covered.
- Changing metadata wording or URL formatting requires synchronized updates to multiple validators.

## Test/Build Signals
- Registered after `ssa` and guarded by `plugin_default_version_check`.
- Expected success signal is a warning carrying `CWE-242` and rule `STR34-C` in all output formats.
