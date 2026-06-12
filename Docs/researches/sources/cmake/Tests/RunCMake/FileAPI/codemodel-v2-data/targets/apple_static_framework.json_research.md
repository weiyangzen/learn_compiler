# Research: sources/cmake/Tests/RunCMake/FileAPI/codemodel-v2-data/targets/apple_static_framework.json

## Purpose
This fixture is a fragment target fixture that focuses on framework naming and artifact paths. It isolates a narrow slice of the target schema so the File API test can assert special-case fields without repeating a full target object.

## Important APIs/Data Structures
The fixture exposes these primary keys: nameOnDisk, artifacts.

## Control Flow
The fixture is intentionally minimal: consumers read `nameOnDisk`, then verify that the emitted `artifacts` path pattern matches the expected framework bundle layout. There is no dependency or compile graph here, only artifact naming resolution.

## Dependencies
This fragment depends on a corresponding full target fixture to supply identity and graph context. Within its narrow scope it still references upstream CMake command sites via backtraces from none.

## Integration Points
The artifact-only fixture integrates with the main framework target and with consumers that resolve framework references from compile/link metadata. Its path regexes are cross-checked by other fixtures that treat framework bundles as dependencies.

## Risks
The risk here is path-shape drift: framework bundles are validated only through regexes, so changes in bundle layout, naming, or imported-location normalization can invalidate the fixture even if the high-level target still exists.

## Test/Build Signals
This fixture is a focused regression signal for a narrow codemodel field set, with provenance back to none. Failures would indicate that the emitter changed the shape or normalization of these specialized fields rather than the whole target schema.
