# Research: sources/cmake/Source/cmImportedCxxModuleInfo.h

## Purpose
Defines the lightweight data model and lookup façade for imported C++ module metadata and generated BMI names.

## Important APIs/Data Structures
- `ImportedCxxModuleInfo` stores a module `Name` and `AvailableBmis`.
- `ImportedCxxModuleGeneratorInfo` stores the generated `BmiName`.
- `ImportedCxxModuleLookup` exposes `Initialized`, `Initialize`, and `BmiNameForSource`.
- Private state includes `DoneInit`, `ImportedInfo`, and `GeneratorInfo`.

## Control Flow
The header shows a two-phase lifecycle: parse external metadata once with `Initialize`, then answer BMI-name queries while caching generated names.

## Dependencies
Uses `std::map`, `std::string`, and `std::vector`; no heavy implementation headers leak into dependents.

## Integration Points
Provides a compact contract for generators or exporters that need to correlate imported module source paths with importable BMI artifacts.

## Risks
The structs use immutable `const` data members, which simplifies stability after construction but means replacement requires new objects. The API also assumes initialization ordering is managed by callers.

## Test/Build Signals
Compile-time signal is strong because the types are simple and self-contained. Runtime coverage should focus on empty initialization, malformed records, and repeated BMI-name queries.
