# Research: sources/cmake/Tests/RunCMake/CMP0163/CMP0118-WARN/CMP0163-NEW-Test9b.cmake

## Purpose
This wrapper places `CMP0163-NEW-Test9b.cmake` into one exact policy cell of the CMP0163/CMP0118 matrix. CMP0118 is intentionally left unset so the test exercises warning-era fallback behavior. CMP0163 is forced to `NEW`. It then derives the matching `CMP0163-Common-*` filename and includes the shared implementation for the actual assertions.

## Important APIs/Data Structures
The file is a tiny policy wrapper. The important CMake entry points are `cmake_policy`, `cmake_path(GET RunCMake_TEST STEM ...)`, `string(REGEX REPLACE ...)`, `include`. The key data items are the derived test stem (`testcase`, `test_file`, or `CMP0163_TESTCASE`) and the policy state selected before the include happens.

## Control Flow
The script fixes the requested policy state, extracts the active test stem from `RunCMake_TEST`, rewrites the policy token to `Common`, and includes the shared body from the parent directory.

## Dependencies
It depends on the RunCMake harness populating `RunCMake_TEST`, on the wrapper filename embedding the policy token, and on a parent `CMP0163-Common-Test*.cmake` file providing the real test logic.

## Integration Points
Its direct integration points are the shared common test in the parent directory and the same-base expectation files in this subset (CMP0163-NEW-Test9b-result.txt, CMP0163-NEW-Test9b-stderr.txt). The wrapper itself does not assert outcomes; it delegates all observable behavior to the included file and the harness that captures stderr/result output.

## Risks
The wrapper is thin, but its naming convention is load-bearing. A mismatch between wrapper stem, `RunCMake_TEST`, and the rewritten common filename causes the wrong common body to run or fail to resolve.

## Test/Build Signals
This is configure-time control logic only. There are no build rules or data files emitted here; success is signaled indirectly by the sibling `-stderr.txt` and optional `-result.txt` artifacts that describe the expected harness output for this policy cell.
