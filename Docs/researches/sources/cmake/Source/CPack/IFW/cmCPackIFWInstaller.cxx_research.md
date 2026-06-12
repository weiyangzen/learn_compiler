# Research: sources/cmake/Source/CPack/IFW/cmCPackIFWInstaller.cxx

## Purpose
Implements installer-level IFW configuration parsing and generation of `config/config.xml` plus staged resources.

## Important APIs/Data Structures
- `ConfigureFromOptions()` maps `CPACK_IFW_PACKAGE_*` options into installer fields.
- `GenerateInstallerFile()` writes IFW XML and copies referenced assets into `config/`.
- `GeneratePackageFiles()` emits either one default package or all package metadata from `Packages`.
- `cmCPackIFWResourcesParser` is a local XML parser that expands `.qrc` resources into the staging tree.

## Control Flow
Configuration parsing first chooses defaults/fallbacks, then validates file-backed options, then handles version-gated features such as `WizardShowPageList`, `DisableCommandLineInterface`, and product images. `GenerateInstallerFile()` lazily resolves `Directory`, emits XML sections in framework-version order, copies assets into staging, writes remote repositories, and expands `.qrc` resources. `GeneratePackageFiles()` either synthesizes a root package or iterates packages created by the generator.

## Dependencies
Uses `cmCPackIFWCommon` for option access and version comparisons, `cmXMLWriter`/`cmXMLParser` for config and resource processing, and `cmSystemTools` for existence checks and file copies. Collaborates directly with `cmCPackIFWPackage` and `cmCPackIFWRepository`.

## Integration Points
Consumes installer-facing `CPACK_IFW_PACKAGE_*` options, plus fallback `CPACK_PACKAGE_*` values. Emits `config/config.xml`, populates `config/` and `resources/`, and embeds remote repository definitions generated elsewhere.

## Risks
Many option failures degrade to warnings and skipped files, so packaging can continue with partially missing branding/resources. Version-gated options are accepted syntactically but ignored on older QtIFW versions. Resource parsing copies files referenced by `.qrc`; malformed or indirect resource layouts can silently reduce installer content.

## Test/Build Signals
Build signals include XML and filesystem dependencies but no direct assertions. Practical validation requires inspecting staged `config.xml`, copied assets, and successful execution by `binarycreator`.
