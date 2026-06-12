# Research: sources/cargo/src/cargo/diagnostics/rules/unused_dependencies.rs

## Purpose
This file implements the parse-time portion of the `unused_dependencies` lint by catching one always-provable case: `build-dependencies` declared for a package that explicitly disables `build.rs`.

## Important APIs/Data Structures
- Static `LINT` metadata documents broader limitations of the full lint.
- `lint_package` is the only function.
- It checks `TomlPackageBuild::Auto(false)` to identify packages with no build script and iterates normalized `build-dependencies`.

## Control Flow
The function exits unless the package section exists and `build = false`. In that case every `[build-dependencies]` entry is known to be unused, so it emits one report per dependency. Each report highlights the full dependency entry, includes the source note on the first emission only, and, when spans are available, offers a patch that removes the dependency stanza.

## Dependencies
It depends on schema enum `TomlPackageBuild`, `Package`/`Workspace`, diagnostics span helpers, and cargo-util-terminal report types.

## Integration Points
This package lint runs in the generic parse pass, but the docs note that a fuller `unused_dependencies` story depends on compiler-target selection elsewhere in Cargo. This file therefore covers the purely manifest-local subset.

## Risks
The implementation is intentionally narrow, which is both a strength and a limitation. It avoids false positives from general dependency usage analysis but also means the parse-pass lint name covers behavior that is broader than this file alone implements.

## Test/Build Signals
No local tests are present. Integration tests should cover `build = false` with and without `build-dependencies`, and packages that still have a build script so the lint stays silent.
