# Research: sources/cmake/Source/cmPackageInfoArguments.h

- Purpose: Declares the PACKAGE_INFO-specific argument container layered on top of project metadata inheritance for package export/install commands.
- Important APIs/data structures: `cmPackageInfoArguments` extends `cmProjectInfoArguments` with `Appendix`, `DefaultLicense`, `DefaultTargets`, `DefaultConfigs`, and `LowerCase`; `Bind` templates register PACKAGE_INFO keywords onto `cmArgumentParser`.
- Control flow: Command code populates the struct through `Bind`, then calls `Check`, `SetEffectiveProject`, and filename/destination helpers such as `GetNamespace`, `GetPackageDirName`, `GetPackageFileName`, and `GetDefaultDestination`.
- Dependencies: Pulls in `cmArgumentParser`, parser type wrappers, and the base `cmProjectInfoArguments` contract; relies on `cmExecutionStatus` in overrides.
- Integration points: Serves as the parsed metadata handoff between command front ends and CPS/package file writers that need normalized names, namespaces, and inherited project values.
- Risks: The template binding pattern must stay consistent with the base class; if keyword registration drifts, PACKAGE_INFO parsing will silently diverge from the documented command surface.
- Test/build signals: Good coverage should validate keyword binding, appendix/lowercase interactions, and destination/name derivation without needing the full package import pipeline.
