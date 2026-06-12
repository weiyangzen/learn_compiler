# Research: sources/cmake/Source/CPack/cmCPackInnoSetupGenerator.h

## Purpose
This header declares the Inno Setup CPack generator and documents, through its helper surface, how much of the final installer is produced by script generation rather than direct archive writing.

## Important APIs/Data Structures
- `cmCPackInnoSetupGenerator` derives from `cmCPackGenerator`.
- Public API is small: constructor/destructor, `CanGenerate`, and the type macro hooks.
- Protected overrides fix the output extension to `.exe`, disable `CPACK_SET_DESTDIR`, disable absolute install destinations, and enable component installation.
- Private helpers split the script-generation pipeline into `ProcessSetupSection`, `ProcessFiles`, `ProcessComponents`, `ConfigureISScript`, `Compile`, and `BuildDownloadedComponentArchive`.
- `PathType` distinguishes Windows-style quoting from native-path quoting.
- The many instruction vectors and `setupDirectives` map are the key data structures used to accumulate generated `.iss` content.

## Control Flow
- The header reveals a pipeline generator: gather metadata and file/component instructions, configure a script from templates, then compile it externally.
- `RequireOption` makes missing-variable validation part of normal control flow.
- `CustomComponentInstallDirectory`, recursive component-path/group helpers, and quoting helpers show that substantial normalization happens before the final script is written.

## Dependencies
- Inherits the shared packaging and component model from `cmCPackGenerator`.
- Uses `cmValue`, `std::map`, `std::vector`, and `std::string` extensively because most behavior is expressed as transformed configuration rather than binary output structures.

## Integration Points
- Designed for factory construction and then deep integration with base-class component staging.
- The override of `SupportsSetDestdir()` to `SETDESTDIR_UNSUPPORTED` is a major integration signal: the base staging behavior must adapt to Inno Setup's installer model rather than standard `DESTDIR` semantics.
- The instruction vectors form the bridge between generic CPack metadata and the Inno Setup template files consumed in the `.cxx`.

## Risks
- The class owns a large amount of mutable generation state, which makes lifecycle expectations important.
- Because many helpers are private and specific to Inno Setup syntax, small changes in script format requirements can force changes across several helpers instead of one emission point.

## Test/Build Signals
- Compile-time override coverage is a good signal that this generator intentionally diverges from generic install-prefix and absolute-destination behavior.
- The declaration of many section buffers is a clue that effective tests should inspect generated `.iss` section content, not only the final installer.
