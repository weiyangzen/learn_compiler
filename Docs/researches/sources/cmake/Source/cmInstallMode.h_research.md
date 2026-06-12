# Research: sources/cmake/Source/cmInstallMode.h

## Purpose
Defines the enum describing low-level install copy/symlink modes known to `file(INSTALL)`.

## Important APIs/Data Structures
- `enum class cmInstallMode` with values `COPY`, `ABS_SYMLINK`, `ABS_SYMLINK_OR_COPY`, `REL_SYMLINK`, `REL_SYMLINK_OR_COPY`, `SYMLINK`, and `SYMLINK_OR_COPY`.

## Control Flow
This header contains no functions; it serves as a shared vocabulary for code that needs to represent install transport semantics.

## Dependencies
No external dependencies beyond the language itself.

## Integration Points
Although not used directly in the listed subset bodies, the enum is part of the install subsystem’s type space and can be consumed by other install-generation or file-command code.

## Risks
Because this enum is a contract type, reordering or renaming values can ripple into serialized or switch-based logic elsewhere.

## Test/Build Signals
Build signal is trivial. Effective validation occurs where mode values are interpreted in downstream install/file command logic.
