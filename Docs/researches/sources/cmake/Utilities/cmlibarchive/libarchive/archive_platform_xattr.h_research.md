# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_platform_xattr.h

## Purpose
Synthesizes a single internal macro indicating whether extended attribute support is available on the configured platform.

## Important APIs/data structures
- Defines `ARCHIVE_XATTR_SUPPORT` if Linux, Darwin, FreeBSD, or AIX xattr probes are enabled.
- Uses internal-only inclusion guards similar to the ACL platform header.

## Control flow
The header only contains preprocessor logic. It inspects lower-level `ARCHIVE_XATTR_*` configuration macros and emits a unified support macro for downstream code.

## Dependencies
- Requires platform configuration headers to define the per-OS xattr feature macros.
- Depends on the internal build/test guard macros.

## Integration points
Code that conditionally compiles xattr preservation or restoration paths can branch on `ARCHIVE_XATTR_SUPPORT` rather than individual OS probes.

## Risks
Incorrect probe macros from configuration would propagate directly to this aggregate flag. The coarse-grained yes/no macro also hides API differences between xattr-capable platforms, so downstream code still has to handle semantic variation.

## Test/build signals
Builds on xattr-capable and xattr-incapable systems should confirm the macro is set appropriately. Dependent modules compiling in or out based on this flag provide the main indirect signal.

