# Research: sources/cmake/Source/cmStdIoInit.h
## Purpose
Declares the lightweight RAII initializer for process-wide standard I/O setup.

## Important APIs/Data Structures
`cm::StdIo::Init` has a constructor, defaulted destructor, move support, and deleted copy operations. The class intentionally has no data members in the public header.

## Control Flow
Constructing an `Init` instance triggers one-time global initialization through the implementation singleton. After that, standard descriptors and `FILE*` streams are expected to be valid.

## Dependencies
Only depends on `cmConfigure.h`.

## Integration Points
Used directly or as a private base class by `cm::StdIo::Console` so stream repair and locale setup happen before console adaptation.

## Risks
The API is simple, but its effect is global and implicit. Callers relying on raw stdio behavior need to account for initialization side effects implemented elsewhere.

## Test/Build Signals
The move-only RAII shape is the main compile-time signal. Runtime confirmation comes from verifying that missing standard descriptors are repaired and stream accessors work afterward.
