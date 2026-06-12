# Research: sources/distcc/test/onetest.py

## Purpose
Implements a narrow CLI wrapper for running exactly one named distcc test case from `testdistcc.py`, while still supporting the suite's valgrind, compression, and pump-mode switches.

## Important APIs/Data Structures
- Mutates module globals in `testdistcc`: `_valgrind_command` and `_server_options`.
- Uses `comfychair.main([selected_test])` to execute a single test class.
- Selects the test by `eval('testdistcc.' + testname)`.

## Control Flow
- Parses leading `--valgrind`, `--valgrind=<cmd>`, `--lzo`, and `--pump` flags from `sys.argv`.
- Requires one remaining positional argument naming a test class in `testdistcc`.
- Invokes `comfychair.main()` with a singleton list or exits by printing module usage text.

## Dependencies
- Imports `testdistcc`, `comfychair`, and `sys`.
- Depends on the global-configuration style used by `testdistcc.py`.

## Integration Points
- Shares the same option semantics as the main distcc suite script, but targets developer-focused single-test execution.
- Relies on `testdistcc` exporting test case classes at module scope.

## Risks
- `eval()` on user-provided test names is flexible but unsafe if used outside a trusted developer context.
- Unknown test names become runtime exceptions rather than structured CLI errors.

## Test/Build Signals
- Acts as a test runner convenience tool rather than build input.
- Correctness is signaled by successful import of `testdistcc` and by `comfychair` executing the selected class.
