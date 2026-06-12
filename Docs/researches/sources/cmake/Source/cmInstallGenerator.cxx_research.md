# Research: sources/cmake/Source/cmInstallGenerator.cxx

## Purpose
Implements the common base behavior for all install generators, including component gating, `file(INSTALL)` script emission, absolute-destination diagnostics, and post-install tweak helpers.

## Important APIs/Data Structures
- Constructor records destination, component, message level, exclusion flags, and diagnostic context.
- `AddInstallRule` is the core emitter that writes `file(INSTALL ...)` code and handles absolute-destination tracking/warnings/errors.
- `CreateComponentTest` computes the conditional expression controlling component-based installation.
- `GenerateScript` wraps generator-specific actions inside the component test.
- Utility helpers include `ConvertToAbsoluteDestination`, `CheckAbsoluteDestination`, `SelectMessageLevel`, `CaptureContext`, `GetDestDirPath`, and the two `AddTweak` overloads.

## Control Flow
Derived generators call into `GenerateScript`, which optionally opens an `if()` guarded by component selection and then dispatches to inherited config/action hooks from `cmScriptGenerator`. `AddInstallRule` converts the abstract install type to the `file(INSTALL)` syntax, appends absolute-destination bookkeeping and policy-controlled warnings/errors, emits permissions/rename/literal arguments, and serializes files or file variables. The tweak helpers conditionally emit extra script blocks for installed files that exist and are not symlinks.

## Dependencies
Depends on `cmScriptGenerator`, `cmLocalGenerator`, `cmMakefile`, `cmDiagnostics`, `cmSystemTools`, and `cmStringAlgorithms`.

## Integration Points
This is the central base class for nearly every install generator in the subset. Its emitted script format and component gating semantics define the behavior of the whole install subsystem.

## Risks
Any regression in `AddInstallRule` impacts all install modes. Absolute-destination handling is especially sensitive because it accumulates paths and can turn warnings into fatal errors depending on caller variables.

## Test/Build Signals
This file needs broad indirect coverage through every install-generator test. Key signals include component gating, absolute destination diagnostics, message-level selection, and serialization of files, rename, and permissions.
