# Research: sources/cmake/Tests/RunCMake/FileAPI/codemodel-v2-data/targets/apple_exe_framework.json

## Purpose
This fixture is a fragment target fixture that focuses on Apple framework compile and link metadata. It isolates a narrow slice of the target schema so the File API test can assert special-case fields without repeating a full target object.

## Important APIs/Data Structures
The fixture exposes these primary keys: compileGroups, link.
`compileGroups` encode compile-time state through `language, sourcePaths, includes, defines, frameworks, compileCommandFragments` and are the main place where language-specific usage requirements appear.

## Control Flow
The fixture flows from compile-group discovery to link-line construction. Framework search paths appear first in `compileGroups.frameworks`, then `link.commandFragments` asserts that the same framework set is transformed into `-F` search-path fragments and library entries with `target_link_libraries` provenance.

## Dependencies
This fragment depends on a corresponding full target fixture to supply identity and graph context. Within its narrow scope it still references upstream CMake command sites via backtraces from ^framework/CMakeLists\.txt$.

## Integration Points
This fragment plugs into the framework target family: the `compileGroups.frameworks` paths are meant to line up with the artifact/name fixtures for static, shared, and imported frameworks, while the `link.commandFragments` show how those paths reach the final link step.

## Risks
Framework handling is platform-sensitive. These regexes assume Apple-style bundle layout, framework search paths, and `-F` link fragments; consumers that normalize paths differently or collapse framework/system distinctions could miss the intent of the test.

## Test/Build Signals
This fixture is a focused regression signal for a narrow codemodel field set, with provenance back to ^framework/CMakeLists\.txt$. Failures would indicate that the emitter changed the shape or normalization of these specialized fields rather than the whole target schema.
