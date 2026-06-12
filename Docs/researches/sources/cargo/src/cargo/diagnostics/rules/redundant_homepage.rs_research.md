# Research: sources/cargo/src/cargo/diagnostics/rules/redundant_homepage.rs

## Purpose
This style lint detects `package.homepage` when it duplicates either `package.repository` or `package.documentation`.

## Important APIs/Data Structures
- Static `LINT` metadata places it in the `STYLE` group.
- `lint_package` delegates to `lint_package_inner`.
- `lint_package_inner` inspects normalized package metadata using `InheritableField`.

## Control Flow
The rule exits unless `homepage` is a concrete value and exactly matches either `repository` or `documentation`. When it finds a duplicate, it emits a primary annotation on `homepage` and a context annotation on the matching field if available, adds the source note, and offers a patch removing the redundant `homepage` assignment. It also handles the workspace-inherited form by extending the deletion span through `workspace = true` when necessary.

## Dependencies
It depends on schema type `InheritableField`, `Package` manifest data, diagnostics span helpers, and cargo-util-terminal reporting primitives.

## Integration Points
This is a package lint in the shared pass framework. It relies on normalized manifest data for semantic equality but uses original spans for fix suggestions.

## Risks
The rule only checks exact string equality. It will not catch semantically equivalent but textually different URLs, and that is a deliberate simplification. Deletion-span logic for inherited fields is another place where TOML layout changes could affect the suggested patch.

## Test/Build Signals
No local tests are present. High-value integration cases are direct values, inherited values, and manifests where `homepage` differs only cosmetically from related URLs.
