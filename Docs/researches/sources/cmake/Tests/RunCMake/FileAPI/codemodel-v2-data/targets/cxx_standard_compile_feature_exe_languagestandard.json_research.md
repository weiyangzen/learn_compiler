# Research: sources/cmake/Tests/RunCMake/FileAPI/codemodel-v2-data/targets/cxx_standard_compile_feature_exe_languagestandard.json

## Purpose
This fixture is a fragment target fixture that focuses on language-standard inference provenance. It isolates a narrow slice of the target schema so the File API test can assert special-case fields without repeating a full target object.

## Important APIs/Data Structures
The fixture exposes these primary keys: languageStandard.
`languageStandard` is isolated here as a small object with a normalized `standard` value and an array of backtrace stacks showing which `target_compile_features` calls forced the inferred standard.

## Control Flow
The fixture reduces control flow to inference provenance: `target_compile_features` calls contribute backtrace stacks, and the resulting normalized `standard` value is the terminal output that downstream codemodel consumers should observe.

## Dependencies
This fragment depends on a corresponding full target fixture to supply identity and graph context. Within its narrow scope it still references upstream CMake command sites via backtraces from ^cxx/CMakeLists\.txt$.

## Integration Points
This fragment integrates with the standard-related executable fixture that supplies the rest of the target object. Together they let the test check both the high-level target record and the isolated language-standard deduction details.

## Risks
Language-standard inference is vulnerable to subtle policy or feature-table changes. The fixture assumes that multiple `target_compile_features` calls collapse to a normalized `11`, so any shift in feature-to-standard mapping will surface here first.

## Test/Build Signals
This fixture is a focused regression signal for a narrow codemodel field set, with provenance back to ^cxx/CMakeLists\.txt$. Failures would indicate that the emitter changed the shape or normalization of these specialized fields rather than the whole target schema.
