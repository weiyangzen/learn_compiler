# Research: sources/distcc/include_server/include_server.py

## Purpose
This module is the include server entry point and request loop for distcc pump mode. It owns CLI option parsing, fork/setup, Unix-socket serving, per-request orchestration, failure fallback behavior, optional verification against the real preprocessor, cleanup, and diagnostic email/reporting paths.

## Important APIs/Data Structures
- Top-level utilities:
  - `Usage()`
  - `ExactDependencies(cmd, realpath_map, systemdir_prefix_cache, translation_unit)`
  - `WriteDependencies(deps, result_file, realpath_map)`
  - `VerifyExactDependencies(...)`
- `_EmailSender`: bounded email reporting helper.
- `Queuingsocketserver`: `UnixStreamServer` subclass with a larger listen queue.
- `DistccIncludeHandlerGenerator(include_analyzer)`: produces the request handler class used by the socket server.
- Process/setup helpers:
  - `_ParseCommandLineOptions()`
  - `_PrintTimes(...)`
  - `_IncludeServerPortReady`
  - `_SetUp(include_server_port)`
  - `_CleanOut(include_analyzer, include_server_port)`
  - `Main()`

## Control Flow
At process level, `Main()` parses options, forks, writes the child PID if requested, waits for the child to signal readiness, and then exits in the parent. The child:
1. Calls `_SetUp()` to create `ClientRootKeeper`, the memoizing analyzer, and the Unix socket server.
2. Runs `serve_forever()` with SIGTERM and keyboard-interrupt cleanup handling.

At request level, the generated `IncludeHandler.handle()`:
1. Reads `currdir` and `argv` from the socket via `distcc_pump_c_extensions`.
2. Creates an `IncludeAnalyzerTimer`.
3. Runs `include_analyzer.DoCompilationCommand(...)`.
4. On success, sends the manifest with `XArgv`.
5. On `NotCoveredError`, warns, optionally emails, returns an empty argv so distcc preprocesses locally, and clears caches on timeout-specific errors.
6. On `SystemExit` or unexpected exceptions, emits stronger diagnostics, returns an empty argv, and usually terminates the include server.
7. Optionally prints observed paths and statistics.

## Dependencies
- Local modules: `basics`, `distcc_pump_c_extensions`, `include_analyzer_memoizing_node`, `statistics`
- Stdlib: `gc`, `getopt`, `glob`, `os`, `re`, `shutil`, `signal`, `socketserver`, `sys`, `tempfile`, `traceback`

## Integration Points
- Owns the only production instantiation path for `IncludeAnalyzerMemoizingNode`.
- Uses the native extension RPC helpers `RCwd`, `RArgv`, and `XArgv`.
- Verification mode shells out to the real compiler preprocessor and compares that exact closure with the analyzer’s approximation.
- Cleanup coordinates with `basics.ClientRootKeeper` client-root generations and socket file lifecycle.

## Risks
- The request path uses `SIGALRM`-driven timeouts while also doing I/O in C extensions and filesystem code; the comments call out this fragility explicitly.
- Several error branches intentionally terminate the whole include server after sending a fallback response, so one internal bug can degrade all later requests until restart.
- `ExactDependencies()` rewrites the command using regex-based `-o` stripping plus `os.system`, which is simple but brittle around unusual shell quoting.
- Email/reporting code is dynamically imported and best-effort; failures are logged but otherwise ignored.

## Test/Build Signals
- `include_server_test.py` directly exercises the request handler’s exception paths and email/fallback behavior.
- End-to-end analyzer correctness from `include_analyzer_test.py` is an indirect signal because the server wraps that analyzer unchanged.
- A working build requires the extension RPC module to be importable; otherwise the server cannot speak the distcc protocol.
