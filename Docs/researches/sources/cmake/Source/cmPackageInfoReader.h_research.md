# Research: sources/cmake/Source/cmPackageInfoReader.h

- Purpose: Declares the CPS/Common Package Specification reader that loads package JSON and materializes imported CMake targets from it.
- Important APIs/data structures: `cmPackageRequirement` captures dependency name/version/components/hints; `cmPackageInfoReader` stores `Path`, `Data`, `Prefix`, `ComponentTargets`, `DefaultConfigurations`, and `DefaultLicense`; public APIs expose `Read`, version accessors, `ParseVersion`, `GetRequirements`, `GetComponentNames`, `ImportTargets`, and `ImportTargetConfigurations`.
- Control flow: Callers create an instance through `Read`, query package metadata, then invoke import methods that allocate imported targets and later merge supplemental configuration files onto them.
- Dependencies: Uses `Json::Value`, `cmStateEnums::TargetType`, and forward-declared `cmMakefile`, `cmExecutionStatus`, and `cmTarget`; version parsing is currently specialized to the nested `Pep440Version` representation.
- Integration points: Sits between CPS files on disk and CMake’s imported-target model, feeding `find_package`-style package resolution or package appendix processing.
- Risks: The class keeps mutable target maps across parent/supplemental readers; incomplete schema support and partial version-schema parsing mean newer CPS features can be ignored or rejected.
- Test/build signals: Tests should exercise base file reads, appendix/supplemental reads, requirement extraction, version parsing, and target import with multiple component/configuration shapes.
