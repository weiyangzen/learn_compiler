# Research: sources/gcc/gcc/testsuite/lib/sarif-schema-2.2-prerelease-2024-08-08.json

## Purpose
Captures a prerelease SARIF 2.2 schema snapshot dated 2024-08-08 so GCC can validate or experiment against an updated SARIF contract beyond 2.1.0.

## Important APIs/Data Structures
The root object still requires `version` and `runs`, but adds newer schema metadata such as `$id` and supports a top-level `guid`. Reusable types are stored under `$defs` instead of `definitions`, reflecting newer JSON Schema conventions. Relevant entries for this subset remain `run`, `result`, `location`, `fix`, and `logicalLocation`, each exposing the same broad testing surfaces as 2.1.0: artifacts, invocations, locations, related locations, fixes, and logical locations.

## Control Flow
Like any schema, this is declarative. Validation engines recursively follow `$defs` references, enforce property/type constraints, and reject documents that violate required members or allowed shapes.

## Dependencies
Targets JSON Schema 2020-12 via `$schema: https://json-schema.org/draft/2020-12/schema`. Consumers therefore need a validator that understands modern dialect features and `$defs`.

## Integration Points
The file sits beside GCC SARIF helpers and can support future tests or migration work that compares GCC output with newer SARIF revisions. It is structurally aligned with the helper module `sarif.py`, though current listed pytest tests assert 2.1.0 output.

## Risks
This is a prerelease schema, so semantics may change before standardization. Mixing it with 2.1.0-oriented emitters or validators can create false failures caused by dialect differences rather than GCC bugs.

## Test/Build Signals
Successful validation would show compatibility with the 2.2 prerelease contract. Failures would help localize version drift, unsupported new fields, or use of a validator that only supports older drafts.
