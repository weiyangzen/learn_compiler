# Research: sources/cargo/src/cargo/core/compiler/artifact.rs

## Purpose
This file derives artifact-related environment variables and validates artifact dependency requirements against package targets in Cargo’s compiler pipeline.

## Important APIs/data structures
The major APIs are `get_env`, `unit_artifact_type_name_upper`, and `match_artifacts_kind_with_targets`. Important data structures include `BuildRunner`, `Unit`, `UnitDep`, `ArtifactKind`, `Target`, `TargetKind`, `HashMap<String, OsString>`, and `HashSet<(&ArtifactKind, &Target)>`.

## Control flow
`get_env` first synthesizes `CARGO_BIN_EXE_*` variables for test and bench units, including placeholders for check-mode builds, then scans artifact-producing dependencies and exports directory/file environment variables for their outputs. `match_artifacts_kind_with_targets` walks requested artifact kinds and confirms the dependency package has matching targets, failing with a contextual error if any required artifact kind is absent.

## Dependencies
It depends on compiler graph types such as `BuildRunner`, `Unit`, `UnitDep`, file-output metadata like `FileFlavor`, and dependency metadata like `ArtifactKind`. It also uses core package/target abstractions and standard collections.

## Integration points
This file plugs into the compiler backend where unit dependencies and build outputs are already known. The produced environment variables are consumed by downstream build/test execution, and the artifact-kind matching enforces consistency between manifest-declared artifact dependencies and actual package targets.

## Risks
Environment variable naming and placeholder behavior are compatibility-sensitive, especially for `cargo check` where binaries are not actually built. The artifact-kind matching logic also assumes only certain target kinds can be artifacts, using `unreachable!` for invalid internal states.

## Test/build signals
There are no inline tests in this file, but it is full of typed compiler-domain logic and explicit erroring on missing artifacts. Build correctness is strongly tied to whether unit outputs, target metadata, and environment naming conventions stay aligned.
