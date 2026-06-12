# Research: sources/cmake/Source/cmSourceGroup.h

## Purpose
Declares the source-group tree structure and the helper container used to associate source files with groups.

## Important APIs/data structures
Defines `cmSourceGroup`, `SourceGroupVector`, and `cmSourceGroupFiles`. The class surface includes regex configuration, explicit-file management, hierarchical child management, matching helpers, and the static `FindSourceGroup` lookup routine.

## Control flow
The interface shows two matching dimensions: explicit file lists and regexes, both applied recursively through child groups. It also exposes a generator-expression resolution step prior to final consumption by generators.

## Dependencies
Uses `cmsys::RegularExpression`, STL maps/sets/vectors/unique_ptr, and forward declarations for `cmLocalGenerator` and `cmSourceFile`.

## Integration points
This header links command parsing (`cmSourceGroupCommand`) with later generator consumption by holding the durable grouping model.

## Risks
The type combines hierarchical ownership, regex semantics, and explicit-file semantics, so precedence rules are implicit in the implementation and must be preserved carefully.

## Test/build signals
The separation of `cmSourceGroup` and `cmSourceGroupFiles` suggests testing both group selection and stable storage of grouped file vectors.
