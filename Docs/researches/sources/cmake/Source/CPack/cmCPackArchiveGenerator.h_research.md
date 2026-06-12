# Research: sources/cmake/Source/CPack/cmCPackArchiveGenerator.h

## Purpose
Declares the reusable archive-generator base class built on `cmArchiveWrite`.

## Important APIs/Data Structures
- Static factories cover the supported archive/compression combinations.
- Core protected API includes `InitializeInternal()`, `PackageFiles()`, `PackageComponents()`, `PackageComponentsAllInOne()`, and `addOneComponentToArchive()`.
- Private helpers derive archive filenames and per-component filenames.
- Stores compression mode, archive format string, output extension, and optional UID/GID.

## Control Flow
The header exposes a template-method style design: subclasses may override `GenerateHeader()` and extension/prefix behavior, but most archive writing flows through this base implementation.

## Dependencies
Inherits from `cmCPackGenerator` and depends on `cmArchiveWrite`.

## Integration Points
Acts as the implementation base for direct archive generators and specialized subclasses like the Cygwin binary/source generators.

## Risks
The class combines factory responsibilities, option handling, and packaging behavior. Changes in filename computation or component-handling policy affect many derived generators simultaneously.

## Test/Build Signals
Header changes require wide archive-generator regression testing across multiple formats and subclasses.
