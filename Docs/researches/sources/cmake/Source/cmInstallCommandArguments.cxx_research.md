# Research: sources/cmake/Source/cmInstallCommandArguments.cxx

## Purpose
Implements reusable argument parsing and validation helpers for `install()` subcommands and artifact-specific argument groups.

## Important APIs/Data Structures
- `cmInstallCommandArguments` binds common keywords like `DESTINATION`, `COMPONENT`, `PERMISSIONS`, `CONFIGURATIONS`, `OPTIONAL`, and namelink controls.
- `PermissionsTable` enumerates valid permission tokens.
- `Finalize` normalizes the destination and validates permissions.
- `cmInstallCommandIncludesArgument` parses `INCLUDES` sections.
- `cmInstallCommandFileSetArguments` extends the generic parser with `FILE_SET`.

## Control Flow
Construction installs different `DESTINATION` normalization callbacks depending on policy `CMP0177`: preserve old spelling, warn on non-normal form without generator expressions, or normalize eagerly / wrap genex destinations in `$<PATH:CMAKE_PATH,NORMALIZE,...>`. Getter methods fall back to a linked `GenericArguments` object when the local section does not specify a value. `Finalize` validates permission tokens and converts the stored destination to Unix slashes. Auxiliary parsers perform simple section-specific extraction.

## Dependencies
Depends on `cmArgumentParser`, `cmPolicies`, `cmCMakePath`, `cmGeneratorExpression`, `cmMakefile`, `cmRange`, `cmStringAlgorithms`, and `cmSystemTools`.

## Integration Points
This file is the shared argument layer used heavily by `cmInstallCommand.cxx`. It allows artifact-specific sections like `LIBRARY`, `RUNTIME`, and `FILE_SET` to inherit generic install options cleanly.

## Risks
Policy-dependent destination rewriting can materially alter generated install scripts. The permission validator is strict but only returns a boolean, so callers must propagate failure correctly or diagnostics become weak.

## Test/Build Signals
Good signals are parser tests around `CMP0177`, permission validation, generic-argument inheritance, namelink semantics, and `FILE_SET`/`INCLUDES` section parsing.
