# Research: sources/cmake/Tests/RunCMake/CheckModules/CMP0075-stderr.txt

## Purpose
This text artifact is part of the `CheckModules` RunCMake test family and exists to pin an expected tool output or harness status.

## Important APIs/Data Structures
The relevant data structure is the raw line-oriented text payload consumed by the matching RunCMake scenario.

## Control Flow
The file itself has no control flow; the harness reads it as expected output, result status, or diagnostic transcript.

## Dependencies
Sibling variants with the same stem: CMP0075.cmake. In-file file references: sources/cmake/Tests/RunCMake/CheckModules/ for policy
  details\.  Use the cmake_policy command to set the policy and suppress this
  warning\.

  CMAKE_REQUIRED_LIBRARIES is set to:

    does_not_exist

  For compatibility with CMake 3\.11 and below this check is ignoring it\.
Call Stack \(most recent call first\):
  CMP0075\.cmake:11 \(check_include_file\)
  CMakeLists\.txt:[0-9]+ \(include\)
This warning is for project developers\.  Use -Wno-author or -Wno-policy to
suppress it\.
+
CMake Warning \(policy\) at [^
]*/Modules/CheckIncludeFileCXX\.cmake:[0-9]+ \(cmake_policy\):
  Policy CMP0075 is not set: Include file check macros honor
  CMAKE_REQUIRED_LIBRARIES\.  Run , sources/cmake/Tests/RunCMake/CheckModules/ for policy
  details\.  Use the cmake_policy command to set the policy and suppress this
  warning\.

  CMAKE_REQUIRED_LIBRARIES is set to:

    does_not_exist

  For compatibility with CMake 3\.11 and below this check is ignoring it\.
Call Stack \(most recent call first\):
  CMP0075\.cmake:26 \(check_include_file_cxx\)
  CMakeLists\.txt:[0-9]+ \(include\)
This warning is for project developers\.  Use -Wno-author or -Wno-policy to
suppress it\.
+
CMake Warning \(policy\) at [^
]*/Modules/CheckIncludeFiles\.cmake:[0-9]+ \(cmake_policy\):
  Policy CMP0075 is not set: Include file check macros honor
  CMAKE_REQUIRED_LIBRARIES\.  Run .

## Integration Points
It integrates as a golden text sidecar in `sources/cmake/Tests/RunCMake/CheckModules`, usually alongside a scenario script and possibly `-result.txt`, `-stdout.txt`, or `-stderr.txt` siblings.

## Risks
Text expectations are brittle: small wording changes, path formatting differences, or tool-version churn can fail the test even when the underlying behavior is still acceptable.

## Test/Build Signals
The artifact is a golden text expectation consumed by the RunCMake harness to validate one narrow behavior. Representative content: ^CMake Warning \(policy\) at [^ ]*/Modules/CheckIncludeFile\.cmake:[0-9]+ \(cmake_policy\): Policy CMP0075 is not set: Include file check macros honor
