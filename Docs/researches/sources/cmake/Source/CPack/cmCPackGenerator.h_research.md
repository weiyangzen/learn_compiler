# Research: sources/cmake/Source/CPack/cmCPackGenerator.h

## Purpose
This header defines the abstract base class for all CPack generators. It captures the shared packaging contract, common state, component/group modeling hooks, and policy switches that concrete generators specialize.

## Important APIs/Data Structures
- Core lifecycle methods are `Initialize`, `DoPackage`, `InitializeInternal`, and the virtual `PackageFiles`.
- Option accessors (`SetOption`, `SetOptionIfNotSet`, `GetOption`, `GetOptions`, `IsSet`, `IsOn`, `GetOptionIfSet`) expose the generator's mutable configuration surface.
- Installation hooks break staging into overridable phases: install commands, install scripts, installed directories, CMake project installs, preinstall targets, and per-project install execution.
- `CPackSetDestdirSupport` defines four policy levels: supported, internally supported, should not be used, and unsupported.
- `ComponentPackageMethod` defines the three component-to-package mapping modes plus an unknown sentinel.
- Persistent state includes `packageFileNames`, `toplevel`, `files`, `CMakeProjects`, `InstallationTypes`, `Components`, `ComponentGroups`, `Name`, `InstallPath`, `Logger`, and `MakefileMap`.
- The `cmCPackTypeMacro` and `cmCPackLogger` macros standardize factory creation/type reporting and file/line logging.

## Control Flow
- The comments and virtual surface show a template-method design: the base class owns setup, staging, and artifact copying, while subclasses usually override only format-specific pieces.
- Component-related virtuals (`SupportsComponentInstallation`, `WantsComponentInstallation`, `GetComponent*` helpers, install suffix/name hooks) indicate that component semantics are first-class and not bolted on later.
- `PrepareGroupingKind`, `GetSanitizedDirOrFileName`, and suffix helpers define the policy layer concrete generators can tweak without rewriting the whole pipeline.

## Dependencies
- Depends on CMake runtime types such as `cmMakefile`, `cmGlobalGenerator`, `cmInstalledFile`, `cmCryptoHash`, and component-group data structures.
- Includes `cmSystemTools`, `cmValue`, `cm_sys_stat.h`, and standard library containers because both configuration access and staging hooks are part of the public/protected contract.

## Integration Points
- Every concrete generator in this directory is wired through this interface.
- The type macro is the expected integration point for `cmCPackGeneratorFactory`.
- The presence of `ReadListFile`, template lookup/configuration hooks, and component graph accessors makes this base class the main seam between CPack modules/scripts and compiled generators.

## Risks
- The base class carries a large mutable surface and many protected data members, so subclasses can become tightly coupled to implementation details instead of just virtual methods.
- Macros hide factory and logging behavior; misuse of `Logger` or failure to set it before packaging would produce fragile runtime failures.
- Because option storage is delegated to `cmMakefile`, generator correctness depends on external script state as much as on C++ logic.

## Test/Build Signals
- Signature changes here are high-impact and provide strong compile-time regression detection across all concrete generators.
- The enums and hook set are good architectural test points: any new generator behavior that does not fit them will likely require base-class evolution rather than local patches.
