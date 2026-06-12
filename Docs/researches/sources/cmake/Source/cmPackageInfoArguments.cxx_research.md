# Research: sources/cmake/Source/cmPackageInfoArguments.cxx

- Purpose: Implements PACKAGE_INFO validation and naming rules on top of generic project metadata behavior.
- Important APIs/data structures: Defines `CommandName`, `Check`, `SetEffectiveProject`, `GetNamespace`, `GetPackageDirName`, `GetPackageFileName`, and `GetDefaultDestination`; uses `ENFORCE_REQUIRES` and `ENFORCE_EXCLUSIVE` macros for error reporting.
- Control flow: `Check` first rejects mutually exclusive appendix/package metadata combinations and `COMPAT_VERSION` or `VERSION_SCHEMA` without `VERSION`, then delegates to `cmProjectInfoArguments::Check`; `SetEffectiveProject` suppresses inheritance for appendix exports.
- Dependencies: Uses `cmExecutionStatus` for diagnostics, `cmSystemTools::LowerCase` for on-disk naming, and `cmStrCat` for stable filename/path assembly.
- Integration points: Consumed by PACKAGE_INFO-producing commands before CPS files are generated; helper methods feed namespace strings and default installation destinations into export logic.
- Risks: Appendix mode intentionally blocks inherited package metadata, so callers that expect fallback project defaults will get different behavior; lowercase file mode changes package directory/file resolution and can break downstream lookups if inconsistent.
- Test/build signals: Validation should cover appendix exclusivity, missing-version errors, lowercase naming, and root-prefixed versus default `cps/<pkg>` destination computation.
