# Research: sources/cmake/Source/CTest/cmCTestTestHandler.h

## Purpose
Declares the public contract and data model for CTest test execution. The header defines the option structures, per-test metadata, per-result payloads, and the handler API that the rest of CTest builds around.

## Important APIs/Data Structures
- `cmCTestTestOptions` carries filter expressions, truncation policy, scheduling knobs, label filters, resource-spec inputs, coverage-tool selection, and JUnit output paths.
- `cmCTestTestProperties` is the core per-test data structure: command line, directory, dependencies, regex expectations, environment edits, fixtures, labels, resource groups, timing, and backtrace metadata.
- `cmCTestTestResult` packages the runtime outcome, including return code, status, execution time, output blobs, measurement output, instrumentation file, and the owning `cmCTestTestProperties` pointer.
- Public methods such as `ProcessHandler`, `PopulateCustomVectors`, `AddTest`, `SetTestsProperties`, `SetDirectoryProperties`, `AddConfigurations`, `FindExecutable`, and `ParseResourceGroupsProperty` define the handler interface.

## Control Flow
- Callers populate options and test definitions first, then invoke `ProcessHandler` to execute the handler lifecycle implemented in the paired `.cxx` file.
- The nested structs encode the information that flows from CMake/CTest parsing into scheduling, process execution, XML generation, and summary printing.

## Dependencies
- Depends on `cmCTestGenericHandler`, `cmCTest`, `cmCMakePresetsGraph`, `cmListFileBacktrace`, `cmsys::RegularExpression`, and duration/optional/string-view support types.

## Integration Points
- Used by script commands, CLI test execution, `cmCTestRunTest`, and `cmCTestMultiProcessHandler` as the canonical source of test metadata and runtime result shape.
- The preset-mapping helper keeps preset-driven execution and script-command execution from drifting apart when new test options are added.

## Risks
- The header exposes a large surface area; mismatches between these declarations and downstream XML/reporting code can create subtle behavior drift.
- Because the structs carry raw strings for many policies and regexes, validation quality in the implementation layer is critical.

## Test/Build Signals
- Build/test signal comes from the breadth of state carried here: output truncation, fixture/resource settings, environment edits, and preset-driven options all influence observable test behavior.
- The paired implementation is the place where invalid values become explicit log errors or handler failures.
