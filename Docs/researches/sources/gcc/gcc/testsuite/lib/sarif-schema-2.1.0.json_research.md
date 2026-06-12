# Research: sources/gcc/gcc/testsuite/lib/sarif-schema-2.1.0.json

## Purpose
Defines the SARIF 2.1.0 JSON Schema used by GCC tests to validate generated `.sarif` output against the OASIS SARIF 2.1.0 standard.

## Important APIs/Data Structures
The root schema is an object requiring `version` and `runs`. Root properties include `$schema`, `version`, `runs`, `inlineExternalProperties`, and `properties`. Reusable types live under `definitions`; notable entries for this test subset are `run`, `result`, `location`, `fix`, and `logicalLocation`. These definitions describe structures consumed by the pytest checks in nearby files, including `invocations`, `artifacts`, `results`, `relatedLocations`, `annotations`, and `artifactChanges`.

## Control Flow
The file is declarative rather than executable. A JSON Schema validator traverses the SARIF document, checks required properties, types, enums, object members, and nested references rooted in `definitions`.

## Dependencies
Targets JSON Schema draft-04 via `$schema: http://json-schema.org/draft-04/schema#`. Validation therefore depends on a validator with draft-04 semantics.

## Integration Points
Used indirectly by GCC’s SARIF-emitting tests through generated SARIF files and validation helpers such as `verify-sarif-file.py` plus any schema-aware tooling in the testsuite. The pytest expectations in `test-error-*.py`, `test-fix-it-hint-c.py`, and `test-labelled-ranges.py` mirror fields modeled here.

## Risks
Because the schema is large and normative, local edits can easily desynchronize GCC tests from the published SARIF 2.1.0 contract. Draft-04 behavior also differs from newer schema dialects, so validators must match the intended draft.

## Test/Build Signals
Validation success indicates GCC’s emitted SARIF is structurally compatible with SARIF 2.1.0. Failures usually point to malformed JSON, missing required fields, or schema-version drift.
