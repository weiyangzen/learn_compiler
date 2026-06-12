# Research: sources/cmake/Tests/RunCMake/FileAPI/cmakeFiles-v1-FailConfigure-check.py

## Purpose
This Python checker is part of the `FileAPI` verification layer. It loads generated CMake file API or harness output artifacts and asserts that the produced structure matches the expected contract for the scenario named by `cmakeFiles-v1-FailConfigure-check.py`.

## Important APIs/Data Structures
Important APIs are Python module imports and helper functions such as `check_reply_client_bar`, `check_reply_client_foo`, `check_error`, `check_cmake`, `check_reply`, `check_objects`. In practice these scripts operate on parsed JSON objects, lists, dictionaries, and schema-like key sets rather than custom classes.

## Control Flow
Control flow is assertion-driven: the script imports shared helpers, reads one or more generated files, descends through nested objects, and raises on the first mismatch. The visible implementation pattern here is: from check_index import * import os def check_reply(r): assert is_dict(r) assert sorted(r.keys()) == [ "client-bar", "client-foo", "cmakeFiles-v1", ] check_reply_client_bar(r["client-bar"]) check_reply_client_foo(r["client-foo"]) check_e...

## Dependencies
Dependencies in the listed subset include companion check helpers or data files such as `sources/cmake/Tests/RunCMake/FileAPI/cmakeFiles-v1-FailConfigure-check.cmake` and any directly imported files named in the script body. The script is invoked by a sibling `*-check.cmake` wrapper through `execute_process()`.

## Integration Points
This file integrates with RunCMake by returning success on exact structure matches and failure on any API drift. In the FileAPI area, it also ties static baseline data under `codemodel-v2-data` or reply indices to concrete object-version checks.

## Risks
These checkers are deliberately strict. They can fail on benign ordering changes, version bumps, schema refinements, filename changes, or platform-specific output differences unless the assertions are kept aligned with the producing CMake code.

## Test/Build Signals
The primary signal is the Python process exit status captured by the surrounding CMake test. Assertion failures, missing JSON keys, or unexpected reply files are treated as test failures.
