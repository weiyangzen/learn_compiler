# Research: sources/cmake/Source/cmSbomArguments.cxx

## Purpose
Implements parsing helpers and validation logic for SBOM-related command arguments.

## Important APIs/data structures
Key APIs are `Check`, `GetNamespace`, `GetPackageDirName`, `GetDefaultDestination`, `GetFormat`, and `GetPackageFileName`. Internally it uses a small `SbomFormatPattern` table and the `SbomFormat` enum to map user strings to supported formats.

## Control flow
`ParseSbomFormat` resolves empty input to the default SPDX JSON format and otherwise matches known names/aliases. `Check` validates package names via `cmGeneratorExpression::IsValidTargetName`, forbids `:` in package names, and rejects unknown formats. Helper getters derive namespace, output directory, default destination, format, and filename extension from the parsed state.

## Dependencies
Uses `cmsysString_tolower`, `cmExecutionStatus`, `cmGeneratorExpression`, and `cmStringAlgorithms`.

## Integration points
This code extends `cmProjectInfoArguments`, so it plugs into higher-level argument parser flows for commands that need SBOM configuration.

## Risks
Supported formats are table-driven and currently narrow, so callers depending on additional aliases or formats will fail validation. `GetPackageFileName` lowercases the file extension, which is fine for current formats but is an implicit normalization policy.

## Test/build signals
The presence of explicit validation branches suggests useful checks for invalid package names, invalid formats, default-format behavior, and generated destination/path naming.
