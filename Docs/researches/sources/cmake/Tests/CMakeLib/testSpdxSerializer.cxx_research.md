# Research: sources/cmake/Tests/CMakeLib/testSpdxSerializer.cxx

## Purpose
This file verifies that SPDX SBOM objects serialize into the expected JSON-LD structure through `cmSpdxSerializer`.

## Important APIs/Data Structures
- `cmSbomDocument` with `Context` and `Graph`.
- `cmSpdxDocument`, `cmSpdxCreationInfo`, and `cmSpdxPackage`.
- `insert_back` helper used to append the SPDX document node into the graph.
- `cmSpdxSerializer`, `doc.Serialize(serializer)`, and `serializer.GetJson()`.
- `Json::Value` accessors from the bundled JSON library.

## Control Flow
- The test constructs a minimal SBOM document containing one SPDX document node, one creation-info node, and one root package.
- It serializes the object graph into JSON.
- It asserts that the output is an object with expected `@context`, `@graph`, document type/id, nested creationInfo fields, and package root-element fields.
- `testSpdxSerializer` runs this one helper through `runTests`.

## Dependencies
- `cmSbomObject.h`, `cmSpdx.h`, and `cmSpdxSerializer.h`.
- `<cm3p/json/value.h>` for JSON inspection.
- `<cm/optional>` is included but not materially exercised in the visible test body.
- `testCommon.h`.

## Integration Points
- Validates the serialization boundary from in-memory SPDX/SBOM model objects to JSON-LD output consumed by downstream tooling.
- Confirms type naming conventions such as `SpdxDocument`, `CreationInfo`, and `software_Package`.

## Risks
- The test covers only one minimal happy-path document and does not validate optional-field omission, multi-node graphs, or formatting stability beyond selected fields.
- Exact key names and type strings are asserted, so schema-version changes would require coordinated updates.

## Test/Build Signals
- Pass/fail is driven by `ASSERT_TRUE` and `ASSERT_EQUAL` checks inside `runTests`.
- A successful run returns `0`; any JSON shape mismatch fails the executable.
