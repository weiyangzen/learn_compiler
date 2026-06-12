# Research: sources/cmake/Source/cmImportedCxxModuleInfo.cxx

## Purpose
Implements lookup and deterministic BMI naming for imported C++ modules.

## Important APIs/Data Structures
- `ImportedCxxModuleLookup::Initialize` parses a semicolon list of `name=source[,bmi,bmi...]` records.
- `ImportedInfo` maps source paths to `ImportedCxxModuleInfo`.
- `GeneratorInfo` caches generated BMI filenames per source path.
- `BmiNameForSource` uses `cmCryptoHash` with SHA3-512 and a 12-character truncation to create stable filenames.

## Control Flow
Initialization iterates the encoded module list, skips malformed entries lacking `=`, extracts a source path and optional comma-separated BMI list, and records the result by source path. BMI lookup first checks the generator cache, then uses the imported module name hash when available, otherwise hashes the path directly, stores the derived `.bmi` name, and returns it.

## Dependencies
Uses `cmList` for semicolon-separated decoding, `cmSystemTools::SplitString` for comma splitting, `cmCryptoHash`, and `cmStringAlgorithms`.

## Integration Points
Supports C++ module import/export generation by turning imported-module metadata into repeatable filenames that other install/export code can reference.

## Risks
Malformed entries are silently ignored, which avoids hard failures but can hide upstream metadata bugs. Hash truncation keeps paths short but relies on collision resistance rather than full uniqueness.

## Test/Build Signals
Behavior should be validated with imported-module metadata edge cases and repeated lookups to confirm cache stability. The implementation itself is small and compile-time straightforward.
