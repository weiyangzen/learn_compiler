# Research: sources/distcc/include_server/include_server_test.py

## Purpose
This unittest module stress-tests the include server request handler’s exception and reporting paths by mocking out socket I/O, C-extension RPC calls, and email delivery.

## Important APIs/Data Structures
- `IncludeServerTest`
- `test_IncludeHandler_handle()`: single comprehensive scenario method
- Mocks/stubs for:
  - `distcc_pump_c_extensions.RCwd`
  - `distcc_pump_c_extensions.RArgv`
  - `distcc_pump_c_extensions.XArgv`
  - `socketserver.StreamRequestHandler`
  - analyzer `email_sender`

## Control Flow
The test replaces socket and RPC dependencies, instantiates a real `IncludeAnalyzerMemoizingNode`, wraps it with `include_server.DistccIncludeHandlerGenerator(...)`, and then exercises three cases:
1. Nonexistent translation unit: expects a `NotCoveredError` path and a “Preprocessing locally” message that is not emailed.
2. False cwd from `RCwd`: provokes an internal assertion during cache use, expects the internal-error path, forced email reporting, and the induced exception to escape.
3. Source file containing an absolute include: expects a `NotCoveredError` mentioning the absolute path and suppressed email.

## Dependencies
- Local modules: `basics`, `cache_basics`, `parse_command`, `statistics`, `include_analyzer_memoizing_node`, `include_server`, `distcc_pump_c_extensions`
- Stdlib: `os`, `sys`, `traceback`, `unittest`

## Integration Points
- Verifies that `include_server.py` correctly converts analyzer failures into empty-manifest fallbacks for distcc.
- Uses the real analyzer stack underneath mocked transport/reporting layers, so server error handling is validated against actual analyzer exceptions.

## Risks
- The test relies heavily on monkeypatching global module state and restoring it manually; a partial failure can leak mocks into later tests.
- It asserts on legacy exception-string formatting such as `exceptions.AssertionError`, which is brittle across Python versions.
- Only failure paths are covered; successful socket reply behavior is not asserted in this file.

## Test/Build Signals
- Primary signal for the include server’s operational safety model: fallback to local preprocessing on unsupported or broken cases, with differentiated email behavior.
- Also signals whether request-handler construction still works with a real analyzer instance.
