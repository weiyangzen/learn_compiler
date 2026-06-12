# Research: sources/cmake/Source/cmSourceFile.h

## Purpose
Declares the `cmSourceFile` model object used throughout CMake to represent one source artifact and its associated metadata.

## Important APIs/data structures
The class exposes property mutation/access, full-path resolution, language detection, dependency tracking, custom-command attachment, special source-type tagging, and generated-file queries. It also defines `SpecialSourceType`, `CheckScope`, and constants for important property names.

## Control flow
The interface shows a lazy-resolution design: callers can inspect location metadata without resolving to disk, or they can ask for full path/language and trigger deeper logic. Property access is split between raw `GetProperty` and user-facing `GetPropertyForUser`, reflecting compatibility-sensitive computed-property behavior.

## Dependencies
Depends on `cmCustomCommand`, `cmListFileCache`, `cmPropertyMap`, `cmSourceFileLocation`, `cmSourceFileLocationKind`, and `cmValue`, plus standard memory/string/vector headers.

## Integration points
This class is consumed by makefiles, targets, source groups, property commands, generator logic, and custom-command attachment paths.

## Risks
The API combines object identity, file-system resolution, generated-file state, and user-visible properties in one class, so changes in one area can have wide ripple effects. The regex macros at the bottom also act as a compatibility surface for source/header/resource classification.

## Test/build signals
The header’s breadth indicates that many tests will be indirect, but source-file property, language, generated-file, and special-source-type behavior are the most visible areas to validate.
