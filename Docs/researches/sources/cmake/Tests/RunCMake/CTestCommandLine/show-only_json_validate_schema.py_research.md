# Research: sources/cmake/Tests/RunCMake/CTestCommandLine/show-only_json_validate_schema.py

File profile: Python validation helper; 16 lines / 393 characters.
Suite context: `CTestCommandLine`. RunCMake coverage for `ctest` CLI parsing, scheduling, filtering, JSON output, retry modes, and error reporting.

## Purpose
This helper script validates structured output emitted by the enclosing `ctest` scenario. It encodes the expected JSON schema and semantic field values as executable assertions.

## Important APIs/Data Structures
The script is organized around module-level assertions. It treats decoded JSON dictionaries, lists, booleans, numbers, and regex-matched strings as the core data structures.

## Control Flow
Execution is assertion-driven: helper functions validate nested JSON fragments, and any failed assertion makes the enclosing test fail immediately.

## Dependencies
Runtime dependencies are Python's standard interpreter plus helper modules such as `json`, `jsonschema`, `os.path`, `sys`.

## Integration Points
It integrates as an external semantic checker that validates machine-readable `ctest` output more precisely than a line-based stdout comparison can.

## Risks
The main risk is fixture drift: these files encode narrow expectations that must evolve alongside the tested generator behavior.

## Test/Build Signals
The signal is semantic validation of generated JSON: all assertions must hold for the test to pass.
