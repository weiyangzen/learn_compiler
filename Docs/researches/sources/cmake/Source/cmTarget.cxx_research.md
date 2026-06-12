# Research: sources/cmake/Source/cmTarget.cxx

## Purpose
Implements `cmTarget`, the main in-memory model for a CMake target. This file owns target state such as usage requirements, link libraries, file sets, imported-target resolution, install metadata, and policy-sensitive property behavior.

## Important APIs/Data Structures
`cmTargetInternals` is the private state bag: target type, `cmPropertyMap`, usage-requirement buckets, file sets, utilities, custom commands, install generators, and policy snapshots. `UsageRequirementProperty` stores backtrace-aware property entries. `FileSetType` maps public property names like header/source/module set properties onto `cmFileSet` storage. Public entry points include `SetProperty`, `AppendProperty`, `AddLinkLibrary`, `ImportedGetFullPath`, `GetMappedConfig`, `GetOrCreateFileSet`, and the `Insert*` helpers for include/compile/link data.

## Control Flow
Construction seeds target-local state from the owning `cmMakefile`, snapshots policies, initializes platform booleans, and copies directory-scoped usage requirements for normal targets. Property writes first route through read-only checks, then through usage-requirement handlers or file-set handlers, with special cases for imported/global promotion, CUDA compilation modes, and language standards. Finalization validates link-library marker syntax, appends build-interface include directories when configured, and injects inherited compile definitions. Imported target path lookup flows through policy-dependent configuration mapping and then selects runtime or import artifacts.

## Dependencies
Heavy dependencies include `cmMakefile`, `cmGlobalGenerator`, `cmSourceFile`, `cmGeneratorExpression`, `cmFileSet`, `cmPropertyMap`, `cmTargetPropertyComputer`, `cmSystemTools`, and policy/state helpers from `cmState`/`cmPolicies`.

## Integration Points
Most target-facing commands in this subset eventually mutate this class through `AppendProperty`, `SetProperty`, `Insert*`, `AddUtility`, or file-set APIs. Generator-side code reads back the stored usage requirements, imported locations, file-set names, and install/include entries. Imported-target lookup and policy diagnostics tie this file into configure-time validation.

## Risks
Behavior is highly policy-sensitive (`CMP0073`, `CMP0111`, `CMP0200`, and others), so compatibility changes can alter imported-config selection, path expansion, or diagnostics. Property handling is centralized but large; missing a special-case path can silently desynchronize stored properties from generator expectations. Imported path resolution also has platform-specific branches for Apple frameworks, AIX, and executable export cases.

## Test/Build Signals
This file emits many fatal errors and policy warnings directly, which are the clearest local correctness signals. Build-time behavior depends on successful compilation of broad generator/property infrastructure and on downstream command files exercising these APIs.
