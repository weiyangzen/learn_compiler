# Research: sources/cmake/Source/kwsys/CTestConfig.cmake

## Purpose
`CTestConfig.cmake` defines the dashboard submission metadata for KWSys when it participates in CTest/CDash reporting. It is not executable program logic; it is a small configuration contract consumed by CTest tooling.

## Important APIs/Data Structures
- `CTEST_NIGHTLY_START_TIME`: set to `21:00:00 EDT`, defining the nightly dashboard day boundary.
- `CTEST_SUBMIT_URL`: points submissions at `https://open.cdash.org/submit.php?project=PublicDashboard`.

## Control Flow
There is no algorithmic control flow. CTest reads this file during dashboard-oriented runs and uses the variables to:
- determine how nightly builds are bucketed into dashboard dates;
- know where submission payloads should be sent.

## Dependencies
- Depends on CTest’s convention of loading `CTestConfig.cmake`.
- Uses plain CMake-language `set(...)` commands only.

## Integration Points
- Consumed by standalone or dashboard-enabled KWSys builds that invoke CTest/CDash workflows.
- Works in conjunction with `include(CTest)` from the KWSys build configuration and any dashboard scripts that submit results.

## Risks
- The URL is an operational dependency; if the CDash endpoint changes, dashboard submissions will fail even though local builds still work.
- Nightly start time is timezone-specific, so mismatches between local expectations and dashboard bucketing can make reports appear on unexpected dates.

## Test/Build Signals
- There are no compile-time signals.
- The relevant validation is a CTest dashboard submission run that confirms the configuration is discovered and accepted by the target CDash instance.
- Because the file is tiny, failures are usually environmental or infrastructure-related rather than logic bugs inside the file.
