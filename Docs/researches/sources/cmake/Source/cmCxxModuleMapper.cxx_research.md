# Research: sources/cmake/Source/cmCxxModuleMapper.cxx

## Purpose
Implements module-map generation and internal usage seeding for C++ modules. It converts scan-dependency data into compiler-specific module map content and computes transitive module-usage relationships.

## Important APIs/Data Structures
Important types are `CxxBmiLocation`, `CxxModuleLocations`, `CxxModuleUsage`, and the internal `TransitiveUsage` helper. Key APIs are `CxxModuleMapExtension`, `CxxModuleUsageSeed`, `CxxModuleMapContent`, and `CxxModuleMapOpenMode`, plus `CxxModuleUsage::AddReference`.

## Control Flow
The file first normalizes BMI location states as unknown, private, or known. `CxxModuleUsageSeed` walks scanned objects, records provided-module references, accumulates direct and transitive usage edges, repeatedly resolves internal usage dependencies until fixed point or cycle detection, and reports unresolved modules; `CxxModuleMapContent*` then emits Clang, GCC, or MSVC-specific mapping syntax from those results.

## Dependencies
Depends on `cmScanDepFormat` scan data, `cmSystemTools`, and string utilities. It also relies on `LookupMethod` to preserve whether a module was found by logical name or as an include-based header unit.

## Integration Points
This file sits between C++ module dependency scanning and generator/backend emission. Generators feed it object-level scan results and location callbacks, then write the returned module maps to the compiler invocation environment.

## Risks
Transitive-usage resolution is graph logic with cycle detection, so subtle bugs would show up only in multi-object module graphs. Compiler-specific map formats are also fragile because each toolchain has different command-line expectations and limited support for multiple outputs.

## Test/Build Signals
Error messages for conflicting module references and private-BMI usage are explicit runtime signals. Good coverage requires compiler-specific module tests for Clang, GCC, and MSVC because the emitted formats differ materially.
