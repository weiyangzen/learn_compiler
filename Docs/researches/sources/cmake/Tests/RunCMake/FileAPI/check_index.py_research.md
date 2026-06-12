# Research: sources/cmake/Tests/RunCMake/FileAPI/check_index.py

## Purpose
This Python checker is part of the `FileAPI` verification layer. It loads generated CMake file API or harness output artifacts and asserts that the produced structure matches the expected contract for the scenario named by `check_index.py`.

## Important APIs/Data Structures
Important APIs are Python module imports and helper functions such as `return`, `check`, `check_cmake_version`, `check_cmake_paths`, `check_cmake_generator`, `check_index_object`. In practice these scripts operate on parsed JSON objects, lists, dictionaries, and schema-like key sets rather than custom classes.

## Control Flow
Control flow is assertion-driven: the script imports shared helpers, reads one or more generated files, descends through nested objects, and raises on the first mismatch. The visible implementation pattern here is: import sys import os import json import re import argparse if sys.version_info[0] >= 3: unicode = str long = int def is_bool(x, val=None): return isinstance(x, bool) and (val is None or x == val) def is_dict(x): return isinstance(x, dict...

## Dependencies
Dependencies in the listed subset include companion check helpers or data files such as none within the listed subset and any directly imported files named in the script body. The script is invoked by a sibling `*-check.cmake` wrapper through `execute_process()`.

## Integration Points
This file integrates with RunCMake by returning success on exact structure matches and failure on any API drift. In the FileAPI area, it also ties static baseline data under `codemodel-v2-data` or reply indices to concrete object-version checks.

## Risks
These checkers are deliberately strict. They can fail on benign ordering changes, version bumps, schema refinements, filename changes, or platform-specific output differences unless the assertions are kept aligned with the producing CMake code.

## Test/Build Signals
The primary signal is the Python process exit status captured by the surrounding CMake test. Assertion failures, missing JSON keys, or unexpected reply files are treated as test failures.
