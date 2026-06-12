# Research: sources/cmake/Tests/RunCMake/FileAPI/fileapi_validate_schema.py

## Purpose
Validates listed JSON reply files against a schema during the `FileAPI` test flow, failing immediately on structural mismatches.

## Important APIs/Data Structures
Important APIs/data structures are imports `json`, `jsonschema`, `sys`, schema validation via `jsonschema.validate()`.

## Control Flow
The script reads a manifest of reply files, loads the schema, iterates over each JSON candidate, and aborts on the first validation exception so the harness surfaces a deterministic failure.

## Dependencies
Dependencies are Python module `json`, Python module `jsonschema`, Python module `sys`.

## Integration Points
## Integration points
invoked as a checker from the broader RunCMake/File API test flow.

## Risks
Primary risks are hard assertions can fail noisily if upstream reply structure changes without updating helper logic; schema version skew between fixtures and validator expectations.

## Test/Build Signals
## Test/build signals
fails via Python exception/assertion if generated replies diverge.
