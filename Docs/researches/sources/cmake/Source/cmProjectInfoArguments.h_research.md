# Research: sources/cmake/Source/cmProjectInfoArguments.h

- Purpose: Declares the reusable project-metadata argument container used by features that can inherit metadata from a project definition.
- Important APIs/data structures: Fields include `PackageName`, `Version`, `VersionCompat`, `VersionSchema`, `License`, `Description`, `Website`, `ProjectName`, and `NoProjectDefaults`; core APIs are constructor, `Check`, `SetMetadataFromProject`, virtual `CommandName`, virtual `SetEffectiveProject`, and parser-binding helpers.
- Control flow: Derived classes register these shared keywords, validate base constraints, choose an effective project, and optionally populate unspecified metadata from project variables.
- Dependencies: Uses `cmArgumentParser`, parser type wrappers, and `cmExecutionStatus`.
- Integration points: Base class for PACKAGE_INFO and other export metadata paths that need consistent inheritance and validation rules.
- Risks: The CRTP-like bind helpers are subtle and rely on correct derived/base member typing; derived classes can override project-selection behavior, which changes inheritance semantics.
- Test/build signals: Tests should verify binding of shared keywords, invalid package name rejection, explicit project lookup, and `NO_PROJECT_METADATA` interactions.
