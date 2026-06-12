# Research: sources/cmake/Source/CPack/cmCPackInnoSetupGenerator.cxx

## Purpose
This file implements the Windows Inno Setup backend. It translates staged files, component metadata, and many `CPACK_INNOSETUP_*` options into an `.iss` script and then invokes the Inno Setup compiler (`ISCC`) to build an `.exe` installer.

## Important APIs/Data Structures
- `PackageFiles()` is the orchestrator: gather extra includes, build `[Languages]`, process components, process setup/files, add extra code, configure the script, then compile it.
- `setupDirectives`, `includeDirectives`, `languageInstructions`, `fileInstructions`, `dirInstructions`, `typeInstructions`, `componentInstructions`, `iconInstructions`, `runInstructions`, and `codeIncludes` accumulate sections of the generated `.iss` file.
- `cmCPackInnoSetupKeyValuePairs` plus `ISKeyValueLine()` model ordered Inno Setup key/value emission.
- Component/download support relies on inherited `Components`, `InstallationTypes`, and component file lists populated during staging.

## Control Flow
- `InitializeInternal` disables unsupported top-level-directory packaging, locates `ISCC`, probes its version, enforces version 6+, and records the compiler path.
- `ProcessSetupSection` maps generic `CPACK_*` metadata and Inno-specific overrides into `[Setup]` directives, including architecture validation and override precedence for `CPACK_INNOSETUP_SETUP_*`.
- `ProcessFiles` walks every staged path and emits `[Files]`, `[Dirs]`, `[Icons]`, `[Run]`, and task-related entries, with special handling for components, downloaded archives, desktop links, and menu links.
- `ProcessComponents` builds installation types, component/group entries, downloaded component archives, internal download arrays, and includes the required `ISComponents.pas` helper script.
- `ConfigureISScript` writes all accumulated sections into variables expected by `ISScript.template.in`, then `Compile` runs `ISCC` and logs compiler output on failure.

## Dependencies
- Runtime dependency on Inno Setup `ISCC`; version detection is done by parsing `ISCC /?` output.
- Uses `cmsys::RegularExpression`, `cmList`, `cmSystemTools`, `cmGeneratedFileStream`, and `cmDuration`.
- Uses `Internal/CPack/CPackZIP.cmake` plus an external zip program for downloaded component archives.
- Depends on internal templates `ISScript.template.in` and `ISComponents.pas`.

## Integration Points
- Builds on the base generator's staged tree and component metadata, especially `component->Files` collected during `InstallCMakeProject`.
- Consumes a large option surface: installer appearance, architecture, icons, readme/license pages, shortcuts, downloaded-component hosting, custom code files, and custom install instructions.
- Produces a script file at `CPACK_TOPLEVEL_DIRECTORY/ISScript.iss` and final output under the configured output directory.

## Risks
- The generator is highly option-driven; malformed paired lists such as `CPACK_PACKAGE_EXECUTABLES`, `CPACK_INNOSETUP_MENU_LINKS`, or custom install instructions fail late at packaging time.
- State accumulation vectors are member fields, so repeated reuse of a generator instance without clean reinitialization would be fragile.
- Downloaded-component hashing only has an implementation on `_WIN32`; non-Windows builds can still compile the generator but have weaker verification behavior.
- `CustomComponentInstallDirectory` and `CreateRecursiveComponentGroups` use static local tracking vectors, which can leak state across repeated calls in a long-lived process.

## Test/Build Signals
- Strong runtime validation exists for missing `ISCC`, unsupported Inno version, invalid architecture, missing template files, zip-tool failures, and compiler failures.
- Intermediate artifacts are inspectable: `ISScript.iss`, `ISCCOutput.log`, `CompressZip.log`, and uploaded component zip archives.
- Successful packaging is tightly coupled to template substitution and command execution, so integration tests should verify both script content and `ISCC` invocation.
