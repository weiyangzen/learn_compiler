# Research: sources/cmake/Source/cmFileAPICodemodel.h

## Purpose
This header declares the public File API codemodel dump entry point used by the rest of CMake to materialize the `codemodel` object kind as JSON.

## Important APIs/Data Structures
- `cmFileAPICodemodelDump(cmFileAPI& fileAPI, unsigned int majorVersion, unsigned int minorVersion)` is the only declaration in the file.
- The return type is `Json::Value`, so callers receive a fully constructed JSON tree or a JSON object that may reference sidecar files via `cmFileAPI`.
- The file forward-declares `cmFileAPI` and includes `cm3p/json/value.h`, keeping the interface narrow.

## Control Flow
- There is no implementation logic in the header.
- Callers include this header, invoke `cmFileAPICodemodelDump`, and the actual control flow continues in `cmFileAPICodemodel.cxx`.

## Dependencies
- Depends on `cmConfigure.h` for configuration macros and compile environment setup.
- Depends on `cm3p/json/value.h` because the function returns `Json::Value`.
- Uses a forward declaration instead of including the full `cmFileAPI` definition to reduce compile-time coupling.

## Integration Points
- This declaration is the contract between the File API dispatcher and the codemodel backend implementation.
- Any source file that maps File API object kinds to concrete dump functions can include this header without pulling in the large generator-layer dependency set from the implementation file.

## Risks
- The interface is intentionally minimal, so any signature change will cascade into File API dispatch code and all codemodel call sites.
- Version negotiation is expressed only through major/minor integers, so misuse by callers can produce schema mismatches that the type system cannot prevent.

## Test/Build Signals
- Build signal is simple: compile and link success requires the declaration to match the implementation exactly.
- Runtime signal comes from File API codemodel tests: if the dispatcher can no longer call this function or version arguments are mishandled, codemodel object generation will fail quickly.
