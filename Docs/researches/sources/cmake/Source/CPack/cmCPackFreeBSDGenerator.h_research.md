# Research: sources/cmake/Source/CPack/cmCPackFreeBSDGenerator.h

## Purpose
This header declares the FreeBSD package generator, specializing the archive-generator family for `pkg(8)` output with manifest generation.

## Important APIs/Data Structures
- `cmCPackFreeBSDGenerator` derives from `cmCPackArchiveGenerator`, not directly from `cmCPackGenerator`, which signals reuse of archive-oriented helper behavior.
- Public overrides are `InitializeInternal` and `PackageFiles`.
- Protected helpers `var_lookup` and `write_manifest_fields` separate option retrieval from manifest serialization.

## Control Flow
- The declaration indicates that most work happens in `PackageFiles()`, with `InitializeInternal()` only establishing FreeBSD-specific defaults.
- The protected helpers imply a two-step packaging flow: collect option values, then write shared manifest fields before final package creation.

## Dependencies
- Pulls in both `cmCPackArchiveGenerator.h` and `cmCPackGenerator.h`, showing it sits on top of the archive generator but still depends on generic CPack interfaces.
- Forward-declares `cmGeneratedFileStream`, matching the manifest-writing implementation.

## Integration Points
- Expected to be registered by `cmCPackGeneratorFactory` only when FreeBSD package support is enabled.
- Consumes `CPACK_FREEBSD_*` variables prepared elsewhere and plugs into the shared component packaging model inherited from the base classes.

## Risks
- The narrow public surface hides a fairly stateful implementation; most correctness depends on external option population and libpkg availability rather than on the class interface itself.
- Using `cmCPackArchiveGenerator` as the base can be misleading because the final output path is governed by libpkg semantics, not just generic archive naming.

## Test/Build Signals
- Compile-time signals are straightforward: if archive-generator or stream interfaces change, this subclass will fail fast.
- Runtime activation is controlled by factory-side build flags rather than any custom `CanGenerate()` override in this header.
