# Research: sources/cmake/Source/CTest/cmCTestCoverageHandler.h

## Purpose
Declares the coverage handler contract and the in-memory structures used to collect line and branch coverage before XML emission.

## Important APIs/Data Structures
`cmCTestCoverageHandlerContainer` is the central aggregate type: `TotalCoverage` maps source paths to per-line hit counts and `TotalBranchCoverage` maps to per-line branch hit/total pairs. `cmCTestCoverageHandler` extends `cmCTestGenericHandler` and exposes `ProcessHandler()`, `PopulateCustomVectors()`, and `SetLabelFilter()`. Private members capture exclusions, extra glob inputs, label-to-id maps, per-source labels, and target-directory label sets.

## Control Flow
The header lays out a dispatcher design: one main `ProcessHandler()` entry point fans out to backend-specific readers for GCov, LCOV, PHP, clang, Cobertura, Mumps, Jacoco, Delphi, BlanketJS, Bullseye, and Trace.py. Label loading, filtering, XML label serialization, and uncovered-file discovery are also first-class private phases in the declared control flow.

## Dependencies
The type depends on `cmCTestGenericHandler` for the handler base contract and on `cmsys::RegularExpression` plus STL containers for filter state and aggregate maps. Forward declarations for `cmGeneratedFileStream`, `cmXMLWriter`, and `cmCTest` keep the header relatively light.

## Integration Points
This class is the object that handler commands instantiate for CTest’s coverage dashboard part. Its API surface shows that external callers can supply label filters and custom vectors through makefile-driven customization, while the implementation is expected to report through generic XML/log helpers inherited from the base class.

## Risks
The private API list shows a broad backend matrix in a single class, which increases coupling and makes feature changes likely to touch shared state. The label model uses integer ids plus path-keyed maps, so any inconsistency in short-path generation can break filtering or labeling without type-level protection.

## Test/Build Signals
The header compiles only when all dependent parser declarations and container types remain consistent with the implementation. Any change to the aggregate map types or virtual overrides will ripple into the `.cxx` implementation and into callers that construct or configure the handler.
