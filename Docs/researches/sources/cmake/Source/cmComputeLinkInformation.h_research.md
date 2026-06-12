# Research: sources/cmake/Source/cmComputeLinkInformation.h

## Purpose
Declares the per-target link-information object that generators use after dependency ordering. The header defines the public getters for link items, search paths, runtime paths, and dependency metadata, plus the internal helper structure used to format link features and path-sensitive items.

## Important APIs And Data Structures
Public API centers on `Compute()` and read-only accessors like `GetItems()`, `GetDirectories()`, `GetDepends()`, `GetFrameworkPaths()`, `GetRuntimeSearchPath()`, `GetRPathString()`, `GetChrpathString()`, `GetSharedLibrariesLinked()`, `GetExternalObjectTargets()`, and `GetRuntimeDLLs()`. `Item` is the main output record and stores the emitted value with `ItemIsPath`, target and object-source provenance, and optional feature decoration support.

The class also declares several internal enums that explain behavior: `SharedDepMode` controls how dependent shared libraries are represented, and `LinkType` tracks static versus shared search mode transitions. Feature-related nested classes (`FeatureDescriptor`, `LibraryFeatureDescriptor`, `GroupFeatureDescriptor`) capture the formatting rules for built-in and user-defined link features.

## Control Flow
The header exposes a staged private design. Methods are split into item translation (`AddItem`, `AddTargetItem`, `AddUserItem`, `AddFrameworkItem`, `AddXcFrameworkItem`), implicit/runtime processing (`LoadImplicitLinkInfo`, `AddImplicitLinkInfo`, `AddLibraryRuntimeInfo`, `GetRPath`), parser setup (`ComputeLinkTypeInfo`, `ComputeItemParserInfo`, `ComputeFrameworkInfo`), and feature resolution (`AddLibraryFeature`, `GetGroupFeature`). That layout mirrors the implementation pipeline from initialization through final output queries.

## Dependencies
The declaration pulls in `cmComputeLinkDepends`, `cmListFileCache`, `cmValue`, `cmsys::RegularExpression`, and STL map/set/vector containers. It forward-declares generator, makefile, source-file, framework-ordering, and core CMake types to keep the header lighter than the implementation.

## Integration Points
This type is the public consumer of `cmComputeLinkDepends::LinkEntry` and the main producer of link metadata for local/global generators. Its accessors are also the interface through which rpath logic, framework path emission, and runtime DLL collection leave this subsystem. The feature-decorator API links generator-expression semantics to final command-line emission.

## Risks
The header reveals a very stateful class with many cached platform and policy flags. Because getters expose references into internal vectors and sets, implementation must maintain stable ownership and ordering guarantees after `Compute()`. The nested feature-descriptor design also means malformed or partially initialized feature state could surface far from the original parse site.

## Test/Build Signals
Compile-time signals are strong because generators and related source files depend directly on these declarations. The rich accessor surface suggests tests can validate not only final item sequences but also secondary products like framework paths, runtime DLL lists, and rpath strings.
