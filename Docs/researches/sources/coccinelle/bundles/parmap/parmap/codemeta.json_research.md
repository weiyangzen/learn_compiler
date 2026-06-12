# Research: sources/coccinelle/bundles/parmap/parmap/codemeta.json

## Purpose
Captures software metadata for Parmap in CodeMeta format: identity, licensing, repository, publication, platform support, and authorship.

## Important APIs/Data Structures
- Top-level `SoftwareSourceCode` record with fields like `name`, `version`, `license`, `codeRepository`, and `referencePublication`.
- Arrays for `programmingLanguage`, `operatingSystem`, `relatedLink`, and `author`.

## Control Flow
This is static metadata, not executable code. Consumers read it for packaging, indexing, citation, or repository cataloging.

## Dependencies
Depends only on the CodeMeta schema conventions referenced by `@context`.

## Integration Points
Can feed package registries, metadata harvesters, or documentation tooling that wants structured project information without parsing build files.

## Risks
The main risk is metadata drift: version, dates, repository URLs, and author identifiers can become stale independently of source changes.

## Test/Build Signals
No runtime tests apply. Validation is external: JSON syntax must parse, and schema-aware tooling would reveal missing or malformed metadata.
