# Research: sources/cmake/Source/cmScanDepFormat.h

## Purpose
Declares the small in-memory model and I/O functions for the P1689 dependency-scan format.

## Important APIs/data structures
Defines `LookupMethod`, `cmSourceReqInfo`, `cmScanDepInfo`, and the parse/write free functions.

## Control flow
The model splits dependency information into one primary output, optional extra outputs, and `Provides`/`Requires` entries. Each requirement/provider carries logical names plus optional source and compiled-module paths; requires additionally store lookup semantics.

## Dependencies
Only standard strings/vectors are needed in the header, making the data model easy to include without pulling JSON dependencies into callers.

## Integration points
This header is the contract between scan-dependency producers/consumers and the JSON implementation in `cmScanDepFormat.cxx`.

## Risks
The structures are plain data with no invariants enforced at the type level, so callers must rely on the parse/validation logic or maintain consistency manually when constructing them for writing.

## Test/build signals
The clean separation between data model and serialization functions makes round-trip serialization tests the natural validation strategy.
