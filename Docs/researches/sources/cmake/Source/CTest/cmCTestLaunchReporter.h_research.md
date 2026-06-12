# Research: sources/cmake/Source/CTest/cmCTestLaunchReporter.h

## Purpose
Declares the reporting state object used by `ctest --launch` to turn a wrapped build action into a CTest XML failure/warning fragment.

## Important APIs/Data Structures
The class stores all launcher metadata fields (`OptionSource`, `OptionTargetName`, `OptionObjectDir`, `OptionCommandType`, and others), the real command vector, hashed log filenames, process status, label set, warning regex vectors, and optional source directory. Its API centers on `ComputeFileNames()`, `LoadLabels()`, `IsError()`, the XML writers, and regex/filter helpers.

## Control Flow
The public fields allow `cmCTestLaunch` to populate the reporter incrementally before and after process execution. Once status and log locations are set, the reporter can independently decide if the action is an error and write the corresponding XML.

## Dependencies
The header depends on `cmUVProcessChain.h` for status storage, STL containers, and forward declarations for `cmsys::RegularExpression` and `cmXMLElement`.

## Integration Points
This class is tightly paired with `cmCTestLaunch`, but it isolates file naming, label loading, and XML structure from the process-launch logic.

## Risks
The large number of mutable public fields makes correct initialization order a caller responsibility. Because warnings and suppressions are stored as regex vectors, caller code must load or extend them consistently.

## Test/Build Signals
Build-time signals are layout compatibility with the implementation and with `cmCTestLaunch`. Runtime signals are generated XML fragments and the correct interpretation of process status and labels.
