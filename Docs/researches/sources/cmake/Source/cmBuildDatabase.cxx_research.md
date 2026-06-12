# Research: sources/cmake/Source/cmBuildDatabase.cxx

## Purpose
Implements the module compile database model, JSON serialization/deserialization, merge logic, target extraction, and the `-E cmake_module_compile_db` subcommand. It is a dense utility file at the boundary between generator metadata and on-disk JSON artifacts.

## Important APIs/Data Structures
- Exposes or references `cmBuildDatabase::cmBuildDatabase`.
- Exposes or references `cmBuildDatabase::~cmBuildDatabase`.
- Exposes or references `cmBuildDatabase::GenerateLookupTable`.
- Exposes or references `cmBuildDatabase::HasPlaceholderNames`.
- Exposes or references `cmBuildDatabase::Write`.
- Exposes or references `cmSystemTools::Error`.

## Control Flow
The in-memory half can generate lookup tables, detect placeholder module names, merge component databases, and synthesize a database for one `cmGeneratorTarget` by walking source files, file sets, link visibility, and classified flags. The JSON half writes a schema with sets and translation units, and `Load()` performs aggressive type checking on every JSON field before populating the model. The command-line entry point parses subcommands like verify/merge and uses the load/write helpers to validate or combine database files.

## Dependencies
- Includes `cmBuildDatabase.h`.
- Includes `cstdlib`.
- Includes `set`.
- Includes `utility`.
- Includes `cm/memory`.
- Includes `cm/string_view`.
- Includes `cmext/string_view`.
- Includes `cm3p/json/reader.h`.

## Integration Points
Integrated with the surrounding CMake source layer through direct inclusion and calls from other Source translation units. The file primarily exchanges state through objects declared in the same Source subtree. The listed companion file `sources/cmake/Source/cmBuildDatabase.h` is the closest local implementation/declaration partner.

## Risks
Schema evolution, path normalization, and module-placeholder handling are the major risks. This code also mixes generator internals with disk I/O, so errors can surface either as malformed JSON artifacts or as subtly incomplete translation-unit records.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmBuildDatabase.cxx` with about 583 source lines. Uses the bundled JSON library, which is a strong signal that serialization format compatibility matters.
