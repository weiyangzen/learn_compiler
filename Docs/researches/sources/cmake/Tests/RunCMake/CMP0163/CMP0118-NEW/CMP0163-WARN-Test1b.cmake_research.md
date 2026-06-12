# Research: sources/cmake/Tests/RunCMake/CMP0163/CMP0118-NEW/CMP0163-WARN-Test1b.cmake

## Purpose
This wrapper is a self-decoding policy selector for `CMP0163-WARN-Test1b.cmake`. It derives the policy cell from its own stem instead of from `RunCMake_TEST`, then forwards execution into the matching `CMP0163-Common-*` body under CMP0118=`NEW`.

## Important APIs/Data Structures
The file is a tiny policy wrapper. The important CMake entry points are `cmake_policy`, `cmake_path(GET CMAKE_CURRENT_LIST_FILE STEM ...)`, `string(REGEX MATCH ...)`, `string(REGEX REPLACE ...)`, `include`. The key data items are the derived test stem (`testcase`, `test_file`, or `CMP0163_TESTCASE`) and the policy state selected before the include happens.

## Control Flow
The script optionally fixes CMP0118, reads its own stem, extracts `NEW|OLD|WARN` as the CMP0163 selector, rewrites that token to `Common`, and includes the shared test body.

## Dependencies
It depends on the current filename following the `CMP0163-<mode>-Test...` convention and on a same-numbered `../CMP0163-Common-...cmake` file existing beside the parent directory.

## Integration Points
Its direct integration points are the shared common test in the parent directory and the same-base expectation files in this subset (CMP0163-WARN-Test1b-result.txt, CMP0163-WARN-Test1b-stderr.txt). The wrapper itself does not assert outcomes; it delegates all observable behavior to the included file and the harness that captures stderr/result output.

## Risks
The filename is part of the control plane here. A rename that breaks the `NEW|OLD|WARN` token or the common-file naming pattern silently redirects or breaks the test.

## Test/Build Signals
This is configure-time control logic only. There are no build rules or data files emitted here; success is signaled indirectly by the sibling `-stderr.txt` and optional `-result.txt` artifacts that describe the expected harness output for this policy cell.
