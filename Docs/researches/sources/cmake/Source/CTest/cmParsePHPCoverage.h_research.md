# Research: sources/cmake/Source/CTest/cmParsePHPCoverage.h

## Purpose
Declares the parser used to import xdebug PHP coverage dumps into the shared coverage container.

## Important APIs/Data Structures
- The public API is small: `ReadPHPCoverageDirectory` for ingestion and `PrintCoverage` for diagnostic output.
- Private helpers reflect the underlying serialized-array grammar: `ReadPHPData`, `ReadArraySize`, `ReadFileInformation`, `ReadInt`, `ReadCoverageArray`, and `ReadUntil`.

## Control Flow
- The class expects callers to point it at a directory full of dumped coverage fragments, not at a single normalized report artifact.

## Dependencies
- Depends on forward declarations and stream/string support in the interface.

## Integration Points
- Integrated under the external coverage import path in the CTest coverage handler.

## Risks
- The narrow interface hides a lot of parser statefulness; debugging malformed input requires reading the paired implementation.
- Because the parser mutates the shared coverage container directly, partial success can leave mixed state.

## Test/Build Signals
- Signal comes from whether PHP coverage dump directories can be imported into meaningful source-file hit vectors.
