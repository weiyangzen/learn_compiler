# Research: sources/cmake/Source/cmUuid.h

## Purpose
Declares the `cmUuid` utility class used for deterministic UUID generation and binary/text conversion.

## Important APIs/Data Structures
Public APIs are `FromMd5`, `FromSha1`, and `StringToBinary`. Private helpers cover hex encoding, hash-input construction, digest conversion, binary-to-string conversion, and hex-digit decoding.

## Control Flow
The header itself has no runtime flow, but its API shape shows a split between public generation/parsing operations and private formatting helpers implemented in the `.cxx` file.

## Dependencies
Includes `cmConfigure.h`, standard string/vector headers, and `cm/string_view`. It keeps cryptographic and hashing dependencies out of the interface.

## Integration Points
Consumers can include this header anywhere deterministic UUID creation is needed without taking a dependency on the hashing backend implementation details.

## Risks
The interface exposes byte vectors rather than a dedicated UUID binary type, which is flexible but weakly typed. Callers must know to provide correctly sized namespace data and handle parse failure explicitly.

## Test/Build Signals
This header is lightweight and portable. API stability is the main signal since behavior is implemented entirely in the corresponding source file.
