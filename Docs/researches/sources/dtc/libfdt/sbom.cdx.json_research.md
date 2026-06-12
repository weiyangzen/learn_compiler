# Research: sources/dtc/libfdt/sbom.cdx.json

## Purpose
This file is a CycloneDX SBOM template describing `libfdt` as a distributable component, including license metadata and upstream repository reference.

## Important APIs/Data Structures
- Top-level CycloneDX keys: `bomFormat`, `specVersion`, `version`, and `metadata`.
- The `components` array records package identity, supplier, licenses, and VCS reference.
- Template placeholders like `@VCS_TAG@`, `@VCS_VERSION@`, and `@VCS_SBOM_AUTHORS@` indicate later substitution during release packaging.

## Control Flow
There is no executable control flow. The file functions as structured metadata to be consumed by packaging or release tooling.

## Dependencies
It depends on an external process replacing the placeholder tokens with release-specific values. It also implicitly depends on CycloneDX 1.6 semantics.

## Integration Points
This metadata complements the build and release process for `libfdt`, especially for supply-chain documentation. It references the upstream DTC repository as the VCS source.

## Risks
If placeholder substitution is skipped, the generated SBOM is not release-accurate. The file also describes only the library component; it is not a complete dependency graph by itself.

## Test/Build Signals
There is no compile-time signal here. Validation would come from whatever release tooling renders or validates the CycloneDX document.
