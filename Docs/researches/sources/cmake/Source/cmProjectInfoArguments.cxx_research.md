# Research: sources/cmake/Source/cmProjectInfoArguments.cxx

- Purpose: Implements validation and metadata inheritance for project-derived package/export arguments.
- Important APIs/data structures: Defines constructor, `Check`, `SetMetadataFromProject`, and `SetEffectiveProject`; uses macros for exclusivity/requires checks even though the current base implementation only enforces package-name and project-default rules.
- Control flow: `Check` rejects simultaneous `PROJECT` and `NO_PROJECT_METADATA`, validates package names via `cmGeneratorExpression::IsValidTargetName`, and disallows `:` in package names; `SetMetadataFromProject` first resolves the effective project, then copies missing version/license/description/homepage values from `<Project>_*` definitions.
- Dependencies: Uses `cmExecutionStatus`, `cmGeneratorExpression`, `cmMakefile`, `cmStateSnapshot`, and `cmValue`.
- Integration points: Shared by PACKAGE_INFO/SBOM-style argument classes before file generation or package export logic consumes the metadata.
- Risks: Project inheritance is string-definition based, so missing or stale `<Project>_*` variables silently leave fields empty; implicit project selection only kicks in when `PackageName` matches the current project.
- Test/build signals: Tests should cover invalid package names, unknown explicit project names, auto-selection of current project, and selective inheritance when some fields are already user-specified.
