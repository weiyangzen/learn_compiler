# Research: sources/cmake/Source/cmInstallTargetGenerator.cxx

## Purpose
Implements the main install-script generator for concrete target artifacts: executables, libraries, bundles, frameworks, object libraries, import libraries, and their platform-specific post-processing steps.

## Important APIs/Data Structures
- `GenerateScriptForConfig(...)` is the main emission path. It asks `GetFiles(config)` for the artifact mapping, writes install rules, then surrounds them with pre/post tweak hooks.
- `Files` carries source names, destination names, source/destination subdirectories, install type, namelink behavior, rename mode, and tweak flags.
- `GetFiles(config)` contains the bulk of artifact selection logic, including object-library flattening, relink directory selection, bundles/frameworks, import libraries, and namelink/soname handling.
- Post-processing helpers cover `install_name_tool`, `file(RPATH_CHECK)`, `file(RPATH_CHANGE)`, strip, ranlib, and iOS combined-install rules.

## Control Flow
`Compute` resolves `TargetName` to a local or global generator target. For each configuration, `GenerateScriptForConfig` gets a `Files` description, computes the effective destination, emits pre-install RPATH checks, performs either multi-file install or one-file-at-a-time rename installs, and then emits post-install fixups. `GetFiles` is highly target-type specific and decides both which artifacts exist and how they should be named in the install tree. Platform branches then modify the installed binary in place.

## Dependencies
Key dependencies are `cmGeneratorTarget`, `cmComputeLinkInformation`, `cmInstallGenerator`, `cmGeneratorExpression`, `cmScriptGenerator`, `cmLocalGenerator`, `cmGlobalGenerator`, `cmPolicies`, `cmSystemTools`, `cmTarget`, and `cmake`.

## Integration Points
This is central install-generation logic. It consumes target metadata from `cmGeneratorTarget`, relies on link information for RPATH/install-name remapping, and emits the script fragments that become `cmake_install.cmake`.

## Risks
The file is heavily platform- and policy-dependent. `CMP0095` changes escaping behavior for install RPATHs. Rename installs require perfectly aligned `From`/`To` vectors or the code raises an internal error. Apple, Linux, AIX, Xcode/iOS, import-library, and object-library branches all diverge.

## Test/Build Signals
High-value tests include object-library installs, shared-library namelink modes, executable import libraries, app bundles/frameworks, relink-before-install directories, `INSTALL_REMOVE_ENVIRONMENT_RPATH`, Apple install-name patching, strip/ranlib behavior, and `IOS_INSTALL_COMBINED`.
